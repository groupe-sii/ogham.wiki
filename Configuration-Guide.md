# Configure using properties

Configuration values can be provided by using builders. The builders can either use manually provided properties or
system properties.

## Manual properties

You can set properties manually like this:

```java
		Properties properties = new Properties();
		properties.setProperty("<property 1 key to set>", "<property value>");
		properties.setProperty("<property 2 key to set>", "<property value>");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
```

This will configure the messaging service using your custom properties.

## Properties in a file

You can put properties in file. For example, you can create a file named `messaging.properties`:

```java
property1.key.to.set=<property value>
property2.key.to.set=<property value>
```

Then you can load this file in your code:

```java
		Properties properties = new Properties();
		props.load(getClass().getResourceAsStream("/messaging.properties"));
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
```

This will configure the messaging service using your custom properties.

## System properties

You can directly use System properties using the builder `useDefault` variant:

```java
		// Instantiate the messaging service using default behavior and
		// system properties
		MessagingService service = new MessagingBuilder().useAllDefaults().build();
```

The library will automatically use the System properties if none is specified.

## Properties in file merged with System properties

In order to manage both properties that come from file and properties that come from System properties, you can create a file named for example `messaging.properties`:

```java
property1.key.to.set=<property value>
property2.key.to.set=<property value>
```

Then you can load this file in your code with System properties as backup:

```java
		Properties properties = new Properties(System.getProperties());
		props.load(getClass().getResourceAsStream("/messaging.properties"));
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
```

This will configure the messaging service using your custom properties first and if a property is not found in file, the property will be searched in System properties.


# Email configuration

## Globally configure sender address

You can configure sender address for all sent email by setting the property `ogham.email.from`. The value can either be an email address (`user@domain.host`) or an address with personal information (`User Name <user@domain.host>`). This property is used for every implementation.

## Configure username and password

Some SMTP servers need credentials. When using Java Mail API, you need to provide an `Authenticator`. 

Ogham has a shortcut to declare default authentication mechanism using a username and a password. Just set the two following properties:

 - ogham.email.authenticator.username
 - ogham.email.authenticator.password
 
It will automatically create an `Authenticator` with the provided values.

The Gmail sample shows how to use this feature:

```java
package fr.sii.ogham.sample.standard.email.gmail;

import java.util.Properties;

import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.email.message.Email;

public class BasicGmailSSLSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		properties.setProperty("mail.smtp.auth", "true");
		properties.setProperty("mail.smtp.host", "smtp.gmail.com");
		properties.setProperty("mail.smtp.port", "465");
		properties.setProperty("mail.smtp.socketFactory.port", "465");
		properties.setProperty("mail.smtp.socketFactory.class", "javax.net.ssl.SSLSocketFactory");
		properties.setProperty("ogham.email.authenticator.username", "<your gmail username>");
		properties.setProperty("ogham.email.authenticator.password", "<your gmail password>");
		properties.setProperty("ogham.email.from", "<your gmail address>");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", "email content", "<recipient address>"));
	}

}
```

# SMS configuration



# Template engines configuration



# Select implementation

The library is able to handle many ways to send the same message. For example, sending an email can be done using the following ways:
 
 - Send email through SMTP using Java Mail API
 - Send email through SMTP using Apache Commons Email
 - Send email through SMTP using Spring Email
 - Send email through a SendGrid WebService
 - Send email through any other WebService


The library is using conditions to select the implementation to use at runtime. This section shows how the implementations are selected.
The box colored in grey are implementations that are not available for the moment.

## Exclude dependency

You may want to exclude some implementation libraries due to license not appropriate for example. You can do it directly from your POM by excluding the unwanted dependencies. This is an example if you don't need to send email using SMTP and you don't want to have Java Mail dependency:

```xml
  ...
	<dependencies>
	  ...
		<dependency>
			<groupId>fr.sii.ogham</groupId>
			<artifactId>ogham-core</artifactId>
			<version>${ogham-module.version}</version>
			<exclusions>
				<exclusion>
					<groupId>com.sun.mail</groupId>
					<artifactId>javax.mail</artifactId>
				</exclusion>
				<exclusion>
					<groupId>javax.mail</groupId>
					<artifactId>javax.mail-api</artifactId>
				</exclusion>
			</exclusions>
		</dependency>
		...
	</dependencies>
	...
```


## Select email implementation

![Email implementations selection](images/email_implementations.png)

### Send email using SMTP

To send email using SMTP, you need at least two mandatory properties:

 - mail.smtp.host: the host of the SMTP server
 - mail.smtp.port: the port of the SMTP server

There are many other properties that can be used by the Java Mail API for [configuring the SMTP session](https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html).

This example shows the minimal configuration for:

```java
package fr.sii.ogham.sample.standard.email;

import java.util.Properties;

import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.email.message.Email;

public class BasicSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		properties.put("mail.smtp.host", "<your server host>");
		properties.put("mail.smtp.port", "<your server port>");
		properties.put("ogham.email.from", "<email address to display for the sender user>");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", "email content", "<recipient address>"));
	}

}
```

### Send email through SendGrid

SendGrid requires some authentication information for sending email. You can provide these values directly in properties:

 - ogham.email.sendgrid.username
 - ogham.email.sendgrid.password
 
SendGrid also allows to use directly an API key. You can provide this API key in properties:

 - ogham.email.sendgrid.api.key


```java
package fr.sii.ogham.sample.standard.email;

import java.util.Properties;

import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.email.message.Email;

public class BasicSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		properties.put("ogham.email.sendgrid.username", "<your SendGrid username>");
		properties.put("ogham.email.sendgrid.password", "<your SendGrid password>");
		properties.put("ogham.email.from", "<email address to display for the sender user>");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", "email content", "<recipient address>"));
	}

}
```
