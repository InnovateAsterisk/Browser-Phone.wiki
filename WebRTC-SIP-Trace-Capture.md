With The Browser Phone, SIP messages are transported via the Websocket connection. This connection is made with wss://, and is encrypted with TLS, so you cannot view the SIP messages as they pass over the network. This means typical tools like wireshark are not able to help debug any SIP message.

Although you are able to see Asterisk SIP trace with the Asterisk CLI > `pjsip set logger on`, this may only be giving you half of the story, or it may be overwhelming with too many messages on a busy server.

When it comes to debugging SIP messages on WebRTC, there is a simple but hidden way to see all the messages passed between the server and the browser in plain text.

To do this, follow these steps, but note the UI may look different between Windows and Mac:

1. Right Click on the Phone page, to bring up the context menu, and select **Inspect**. (There are various other ways of bringing up the Developer Tools, but I find this the fastest). Either way the _**Developer Tools**_ will open, and by default be in the _**Elements**_ Tab.

<img width="790" alt="image" src="https://github.com/InnovateAsterisk/Browser-Phone/assets/58937573/c499da93-21ab-4afc-9906-1184a8d9b6f6">

_Note: Mine is oriented to the right of the existing page. Yours my be at the bottom._ 

2. Look for the Tab called, _**Network**_. You will notice however that when you get to the Network tab, it may be empty. This is because the network capture function only works after the Developer Tools is opened.

<img width="1034" alt="image" src="https://github.com/InnovateAsterisk/Browser-Phone/assets/58937573/200ddb8e-2b99-4c46-8930-41dee84f7490">

3. Now that the Developer Tools are open, you can **Reload the page**. You will now see a bunch of entries appear in the Network list as the resources are loaded from the server. Note: If you close the Developer tools, and open it again, you have to reload the page, it just works that way. 

<img width="1094" alt="image" src="https://github.com/InnovateAsterisk/Browser-Phone/assets/58937573/1e892888-2238-412e-a4ca-820e140b2827">

4. If you don't filter the results (see [WS] filter near the right), it will show all the results - this is fine too, either way, select the line with the **Name** as `ws` and the **URL** as `wss://<Your Asterisk Server>`. 

<img width="1094" alt="image" src="https://github.com/InnovateAsterisk/Browser-Phone/assets/58937573/3d538982-59db-47de-815b-d446abf0371a">

5. When you select(click) the line, you will see another set of tabs, appear on the right hand side. Click on _**Messages**_. These are the SIP messages parsed between the browser and the server, in plain text. The Red arrow pointing up indicates that the messages was sent, while the blue arrow pointing down indicates that the message was received.

  

