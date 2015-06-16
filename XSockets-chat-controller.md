### 1 - Let's build a chat!
    
    using XSockets.Core.XSocket;
    using XSockets.Core.XSocket.Helpers;
    
    public class Chat : XSocketController
    {
        public override void OnMessage(IMessage message)
        {
            this.InvokeToAll(message);
        }
    }
    

Lets try it with Putty!

[next](https://github.com/uffebjorklund/NDCOslo-Workshop/wiki/XSockets-chat-state)