## Suggested Friends

All Cashew users from your phone book can be listed as Suggested Friends. We get the phone numbers and email addresses from the phone book and make a service call:

```objc
[CNMMessagingServices       searchForContactsWithEmailAddresses:@[@"matthew.schoen@lextech.com", @"joe.carroll@lextech.com"] andPhoneNumbers:@[@"16304209670",@"16302409670", @"447446955748"] withCompletion:^(NSArray *outgoingContacts, NSError *error) {
if (!error) {
//Update the Suggested list table
}
else {
//Handle failure case
}
}];
```

## Requested Friends
All the Cashew user requests can be listed using this service call:

```objc
[CNMMessagingServices allContactRequestsCompletion:^(NSArray *friendRequest, NSError *error)
{
if(!error)
{ 
// Handle success 
}
else
{
// Handle failure
}
}
```

Friend request can be sent to a suggested contact by making this service call:

```objc

CNMOutgoingContact * contact = self.suggestedContact[indexPath.row];

[CNMMessagingServices sendContactRequestOnOutgoingContact:contact withCompletion:^(CNMOutgoingContact *contact, NSError *error)
{
if(!error) { 
// Handle success 
} else {
// Handle failure
} 
}];

```

Friend request can be accepted by making this service call:

```objc

CNMIncomingContact *contact = self.incomingContacts[indexPath.row];

[CNMMessagingServices acceptContactRequest:contact withCompletion:^(CNMIncomingContact *incomingContact, NSError *error) {
if(!error) { 
// Handle success 
} else {
// Handle failure
}
}];

```

Friend request can be rejected by making this service call:

```objc

CNMIncomingContact *contact = self.incomingContacts[indexPath.row];

[CNMMessagingServices rejectContactRequest:contact withCompletion:^(CNMIncomingContact *incomingContact, NSError *error) {
if(!error) { 
// Handle success 
} else {
// Handle failure
}
}];

```
