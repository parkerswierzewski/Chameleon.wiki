This page will document and explain known issues with the program. It will also provide potential fixes.

### SSH Banner 
You may come across the following error:
```
Exception: Error reading SSH protocol banner
Traceback (most recent call last):
  File "<path-to-paramiko>/paramiko/transport.py", line 2049, in _check_banner
    buf = self.packetizer.readline(timeout)
  File "<path-to-paramiko>/paramiko/packet.py", line 360, in readline
    buf += self._read_timeout(timeout)
  File "<path-to-paramiko>/paramiko/packet.py", line 575, in _read_timeout
    raise EOFError()
EOFError

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<path-to-paramiko>/paramiko/transport.py", line 1904, in run
    self._check_banner()
  File "<path-to-paramiko>/paramiko/transport.py", line 2053, in _check_banner
    raise SSHException(
paramiko.ssh_exception.SSHException: Error reading SSH protocol banner
```
The above output is annoying and spams the prompt, even if verbose is turned off, however from testing I have not seen the results of SSH affected. Chameleon is still able to determine and find SSH credentials. Remember, password spraying isn't going to find credentials 100% of the time, even if valid credentials are in both the login and passwords lists. 

Although the above output looks like an error, you _should_ be able to still receive valid credentials. The error seems to occur due to network congestion or the SSH server returning a bad header. I've provided a list of sources below on potential fixes. In most of the sources it's recommended you increase the timeout time for the function `_check_banner` in `transport.py`. You could also try to edit `chameleon.py` line 178. Instead of `client.connect(target, PORT, username, password)` you could try `client.connect(target, PORT, username, password, <value>=x)`, where "value" is either "timeout" or "banner_timeout" and "x" is the timeout in seconds. It is important to note that if you increase the timeout, or banner_timeout, the program may take longer to complete.

Potential fixes:
* https://stackoverflow.com/questions/25609153/paramiko-error-reading-ssh-protocol-banner
* https://programmerah.com/solved-paramiko-ssh_exception-sshexception-error-reading-ssh-protocol-banner-27285/

