This FAQ is very young.

You read the [tutorial](http://www.quickfixn.org/tutorial/creating-an-application), right?

### How can I put a username/password in the Logon message?

In your `IApplication`, put this in your `ToAdmin` method:

    public void ToAdmin(Message message, SessionID sessionID)
    {
        if(message.Header.GetField(Tags.MsgType)==MsgType.LOGON){
            message.SetField(new QuickFix.Fields.Username("batman"));
            message.SetField(new QuickFix.Fields.Password("gotham123"));
        }
    }
