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

### Can I put custom settings in my config file?

Yes!  This is commonly done with usernames/passwords that the app will insert into Logon messages.

Here is some example code showing you how you can loop through all the sessions defined in your settings file and extract a custom setting "Woot" if it is defined in the session:

    // Create object from file that you supply
    QuickFix.SessionSettings settings = new QuickFix.SessionSettings(file);

    // Get all the session IDs
    HashSet<SessionID> sids = settings.GetSessions();

    // For each session ID, get the session's settings and look for "Woot" key
    foreach (SessionID sid in sids)
    {
        Console.WriteLine("==SessionID: " + sid.ToString()+"==");
        Dictionary settingsDict = settings.Get(sid);
        if (settingsDict.Has("Woot"))
            Console.WriteLine("Woot=" + settingsDict.GetString("Woot"));
        else
            Console.WriteLine("Does not have Woot");
    }
