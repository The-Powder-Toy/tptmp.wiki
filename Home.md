# The Powder Toy Multiplayer  
Main server run by cracker64 and jacob1
## Functions
``local function conSend(cmd,msg,endNull)``  
Send a raw command to the server  
cmd: numerical command  
msg: string to send with command  
endNull: whether to end the message with null  
  
``local function joinChannel(chan)``  
Join a channel on the server  
chan: string, channel to join on the server  
  
``local function connectToServer(ip,port,nick)``  
Connect to a tptmp server  
ip: string, ip or hostname of server  
port: numerical value, port to connect to on server  
nick: string, username used to connect to the server  
*WARNING: ABUSING THIS SETTING (IMPERSONATING SOMEONE, ETC.) MAY RESULT IN BLACKLISTING OF YOUR IP*  
  
``local function disconnected(reason)``  
Disconnect from the server  
reason: string, reason to be displayed to the user in red  
  
``local function shift(s)``  
Shifts a key on the keyboard given by s, used for typing capitals  
  
``local function altgr(s)``  
Returns the key after modification by the altgr key present on some keyboards, used for typing special characters  
  
