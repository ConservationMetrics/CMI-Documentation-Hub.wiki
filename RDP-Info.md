So, this is my solution for now:

- When you login via RDP you will specify a port number
- By default, -1 creates a new session
- The first time you login (scroll down to your username), you'll use the default of port of -1
- Observe carefully the port number assigned as you are logging on. It will be the port number starting with 59 (e.g., 5911)
- If you want to login to the existing session later, you will enter that port number
- If you are unsure of the port numbers of your existing session(s), you can use this command via PuTTY/ssh:
  
       `lsof -Pn +M -i4 | grep Xvnc | grep 59 | grep username`

where `username` is your actual username. You'll see the port(s), e.g., 5911, in this form 127.0.0.1:5911