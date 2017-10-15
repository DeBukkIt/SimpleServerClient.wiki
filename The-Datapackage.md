# The Datapackage
A _Datapackage_ is nothing but a serializable _ArrayList_ containing _Objects_, whose first element is called ID.

## Create a Datapackage
Just create an object from the class _Datapackage_ and give the constructor a _String_ called 'ID' (so the _Datapackage_ can be identified by the remote program later) and at least one and a maximum of many arbitrary objects as payload. For example:
```java
Datapackage myDatapackage = new Datapackage("CHAT_MSG_IDENTIFIER", aUsername, aMessage, aPicture);
```

## Send a Datapackage
User the sendMessage methods provided by Client and Server classes. For example let the client send the above Datapackage to the server:
```java
client.sendMessage(myDatapackage);
```
And that's all.

## Handle a Datapackage
### A non-reply Datapackage
Datapackages that are not sent in response to a different packet, but initial from the server or client, are handled by registering handlers. This usually happens in the Server's preStart method or the Client's constructor. For example as a client let's handle Datapackages with an ID String that equals 'SOME_MESSAGE_IDENTIFICATION':
```java
registerMethod("SOME_MESSAGE_IDENTIFICATION", new Executable() {
	@Override
	public void run(Datapackage msg, Socket socket) {
		doSomethingWith(msg);
	}
});
```
### A reply Datapackage
If a client sends a Datapackage to a server it _always_ waits for the server to send a reply Datapackage. This package is returned by the sendMessage function. This Datapackage contains the default reply ID 'REPLY' on the first index, all other elements (index 1 to size()-1) are payload and can be processed. For example:
```java
Datapackage replyFromServer = client.sendMessage(myDatapackage);
System.out.println(replyFromServer.id()); // REPLY
processSomePayload(replyFromServer.get(1));
processSomeRestOfThePayload(replyFromServer.get(2));
```
Be careful when implementing handler methods on you server: Always send a reply using sendReply(...). Otherwise the requesting client will never stop waiting for the answer package.