If your server needs a `Username` and `Password`, you need to create a `OneShotToken` directly after login.

```cs
if (_server.LoginRequired)
{
   await _server.LoginUserAsync("Username", "Password");
}
KlipperAccessTokenResult oneshot = await _server.GetOneshotTokenAsync();
_server.OneShotToken = oneshot.Result;
_server.StartListening();
```

Otherwise, if you start listenting, the `Websocket` will return with a 401 error.