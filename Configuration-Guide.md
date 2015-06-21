* [Configure using properties](#configure-using-properties)
  * [Manual properties](#manual-properties)
  * [Properties in a file](#properties-in-a-file)
  * [System properties](#system-properties)
  * [Properties in file merged with System properties](#properties-in-file-merged-with-system-properties)
* [Email configuration](#email-configuration)
  * [Configure sender/from address](#globally-configure-sender-address)
  * [Configure username and password](#configure-username-and-password)
* [SMS configuration](#sms-configuration)
  * [Configure sender/from phone numer](#globally-configure-sender-phone-number)
  * [Configure SMPP](#configure-smpp)
* [Template engines configuration](#template-engines-configuration)
  * [Use prefix and suffix](#use-prefix-and-suffix)
* [Select implementations](#select-implementation)
  * [Select email implementation](#select-email-implementation)
  * [Select SMS implementation](#select-sms-implementation)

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

Example:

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
		// ...
		properties.put("ogham.email.from", "foo.bar@test.com");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", "email content", "<recipient address>"));
		// => the sender address is "foo.bar@test.com"
	}

}
```

This global address is used only if nothing is specified in the email. If you explicitly set the sender address in the email constructor or using the setter, this value is used instead of the global one.

```java
package fr.sii.ogham.sample.standard.email;

import java.util.Properties;

import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.email.message.Email;
import fr.sii.ogham.email.message.EmailAddress;

public class BasicSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		// ...
		properties.put("ogham.email.from", "foo.bar@test.com");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", "email content", new EmailAddress("override@test.com"), "<recipient address>"));
		// => the sender address is "override@test.com"
	}

}
```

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

## Globally configure sender phone number

Ogham lets you set the sender phone number directly into properties. This phone number is automatically used for all sent SMS: 

```java
package fr.sii.ogham.sample.standard.sms;

import java.util.Properties;

import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.sms.message.Sms;

public class BasicSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		// ...
		properties.setProperty("ogham.sms.from", "060504030201");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the sms
		service.send(new Sms("sms content", "<recipient phone number>"));
		// => sender phone number is "060504030201"
	}

}
```

If you specify the sender phone number, this value is used instead of the global one:


```java
package fr.sii.ogham.sample.standard.sms;

import java.util.Properties;

import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.sms.message.Sender;
import fr.sii.ogham.sms.message.Sms;

public class BasicSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		// ...
		properties.setProperty("ogham.sms.from", "060504030201");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the sms
		service.send(new Sms("sms content", new Sender("010203040506"), "<recipient phone number>"));
		// the sender phone number is "010203040506"
	}

}

```

## Configure SMPP

[SMPP](http://en.wikipedia.org/wiki/Short_Message_Peer-to-Peer) is the standard protocol to send SMS. SMPP is quite complex and has many configurable properties:

| Property                                             | Description                                                                    | Required | Default value |
|------------------------------------------------------|--------------------------------------------------------------------------------|:--------:|:-------------:|
| ogham.sms.smpp.host                                  | The host of the SMPP or SMSC server                                            |   Yes    |               |
| ogham.sms.smpp.port                                  | The port of the SMPP or SMSC server                                            |   Yes    |               |
| ogham.sms.smpp.systemId                              | The system identifier used for authenticating                                  |   Yes    |               |
| ogham.sms.smpp.password                              | The password for the system identifier                                         |   Yes    |               |
| ogham.sms.smpp.window.size                           | Message exchange may be synchronous, where each peer waits for a response for  |   No     |       1       |
|                                                      | each PDU being sent, or asynchronous, where multiple requests can be issued 7  |          |               |
|                                                      | without waiting and acknowledged in a skew order by the other peer; the number |          |               |
|                                                      | of unacknowledged requests is called a window                                  |          |               |
| ogham.sms.smpp.window.monitor.interval               | Time to wait between two window checks                                         |   No     |   disabled    |
| ogham.sms.smpp.timeout.connection                    | The timeout TCP/IP connection for SMPP session                                 |   No     |  10 seconds   |
| ogham.sms.smpp.timeout.bind                          | The maximum time to wait for the bind response                                 |   No     |   5 seconds   |
| ogham.sms.smpp.timeout.unbind                        | The maximum time to wait for unbind response                                   |   No     |   5 seconds   |
| ogham.sms.smpp.timeout.request                       | The maximum time to wait for an endpoint to respond to a request               |   No     |   disabled    |
| ogham.sms.smpp.timeout.window                        | The maximum time to wait for window response                                   |   No     |   1 minute    |


# Template engines configuration

## Use prefix and suffix

In order to organize your templates and put them at one location, you can set a prefix for templates. This can be done using properties.

Here is the sample without prefix and suffix:

```java
package fr.sii.ogham.sample.standard.email;

import java.util.Properties;

import fr.sii.ogham.context.SimpleBean;
import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.message.content.TemplateContent;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.email.message.Email;

public class HtmlTemplateSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		properties.setProperty("mail.smtp.host", "<your server host>");
		properties.setProperty("mail.smtp.port", "<your server port>");
		properties.setProperty("ogham.email.from", "<email address to display for the sender user>");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", new TemplateContent("classpath:/template/thymeleaf/simple.html", new SimpleBean("foo", 42)), "<recipient address>"));
	}

}
```

And now adding the properties:

```java
package fr.sii.ogham.sample.standard.email;

import java.util.Properties;

import fr.sii.ogham.context.SimpleBean;
import fr.sii.ogham.core.builder.MessagingBuilder;
import fr.sii.ogham.core.exception.MessagingException;
import fr.sii.ogham.core.message.content.TemplateContent;
import fr.sii.ogham.core.service.MessagingService;
import fr.sii.ogham.email.message.Email;

public class HtmlTemplateSample {

	public static void main(String[] args) throws MessagingException {
		// configure properties (could be stored in a properties file or defined
		// in System properties)
		Properties properties = new Properties();
		properties.setProperty("mail.smtp.host", "<your server host>");
		properties.setProperty("mail.smtp.port", "<your server port>");
		properties.setProperty("ogham.template.prefix", "/template/thymeleaf/");
		properties.setProperty("ogham.template.suffix", ".html");
		properties.setProperty("ogham.email.from", "<email address to display for the sender user>");
		// Instantiate the messaging service using default behavior and
		// provided properties
		MessagingService service = new MessagingBuilder().useAllDefaults(properties).build();
		// send the email
		service.send(new Email("subject", new TemplateContent("classpath:simple", new SimpleBean("foo", 42)), "<recipient address>"));
	}

}
```

It allows you to use a simple name for the template instead of the full path

# Select implementation

The library is able to handle many ways to send the same message. For example, sending an email can be done using the following ways:
 
 - Send email through SMTP using Java Mail API
 - Send email through SMTP using Apache Commons Email
 - Send email through SMTP using Spring Email
 - Send email through a SendGrid WebService
 - Send email through any other WebService


The library is using conditions to select the implementation to use at runtime. This section shows how the implementations are selected.
The box colored in grey are implementations that are not available for the moment.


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

## Select SMS implementation

![SMS implementations selection](images/sms_implementations.png)

Currently, only Cloudhopper SMPP is implemented. Other implementations will be available soon.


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

