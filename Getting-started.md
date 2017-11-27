# Getting Started

This document details the process of integrating the Loment Cashew SDK with your mobile application. Before you get started, you have to get your partner ID from your account manager for SAAS integration or network constants for on-premise customers. Please email sales@loment.net to get onboard.

## SDK Integration

Here are the basic integration steps:

* Use [CocoaPods](https://github.com/Loment/sdk-cashew-ios/wiki/Using-CocoaPods) or [Carthage](Carthage)
* Create and use cashew messaging

## Requirements

* iOS 8.x and above

## Integration Steps

* Open project or workspace file after integrating SDK
* In Info.plist file add below properties
  * AMQP_MESSAGE_QUEUE_HOSTNAME
  * AMQP_REQUEST_QUEUE_HOSTNAME
  * AMQP_RESPONSE_QUEUE_HOSTNAME
  * CN_BASE_API_URL
  * HTTP_ATTACHMENT_SERVER_URL
  * HTTP_DIGEST_REALM

Fill the values for the Keys with appropriate URL's along with port numbers.

* Please include below lines of code in App delegate file in the method 

<pre>
- (BOOL)application:(UIApplication *)application 
   didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
...
NSString * clientId = <<Please contact Loment Support for the values>>;
NSString * partnerId = <<Please contact Loment Support for the values>>;
[CNMUserServices registerWithSDK:clientId partnerId:partnerId];
...
}
</pre>

* One above steps are done then you are authorized to use framework and its related functionality.
* In case of any Queries or support please contact Loment team for support support@loment.net 

