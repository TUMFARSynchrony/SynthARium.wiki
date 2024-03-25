# Hosting
**Q: I can load the hub in the browser using localhost, but not when trying from a different computer.<br/>**
A: This means accessing the website from the internet is not (correctly) setup. Have a look at the [hosting guide](Hosting#accessibility-from-the-internet).

**Q: When opening the url of the hub, there is a scary warning. Why is that?<br/>**
A: This happens when using [self-signed certificates](./Hosting#using-an-self-signed-certificate). You need to click "accept the risk" to see the page.

**Q: The page loads, but I cannot see any session.<br/>**
A: This means that no connection to the backend can be established. There can few issues which causes this. First this may be caused by network issues, so first try to open the page on the same computer the hub is running. If this works keep reading the answer of the next question. Second, if the backend is served separately, go to the url the backend prints to the console and also click "accept the risk".

**Q: I can connect to the backend using localhost, but not when trying from a different computer.<br/>**
A: This means that WebRTC cannot establish the connection. Make sure you have entered [ICE servers in the `.env` file](Configuration#frontend-configuration). If it still doesn't work make sure to also add TURN servers, as for some network configurations STUN servers will not work.