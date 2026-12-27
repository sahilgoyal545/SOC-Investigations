A user was visiting a news website when a CAPTCHA appeared, asking them to verify that they were human.

But this wasn't a normal CAPTCHA. It asked the user to press **Win + R**, then **Ctrl + V**, and run whatever was pasted.

Doing this attempted to execute a command through PowerShell, which tried to fetch content from an external website.

Luckily, our existing security controls blocked the activity, and the investigation found no evidence that the system was compromised.

As a precaution, the malicious domain was recommended for blocking through proxy/DNS controls.

### A CAPTCHA should only ask you to complete a simple verification. It should never ask you to open Run, paste commands, or execute anything on your computer.

#### If you ever see instructions like these, don't follow them.

[To View Technical Investigation](./README.md)
