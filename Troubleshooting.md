# Inventory dump

The miner provides a way to dump all of the operational inventory information into a file. This is the most often used to troubleshoot issues that appear account-specific. The dump is done from the point of view of your account, which means it includes information such as:

- The linking status of your Twitch account to all campaigns  
- The drop progress you've made in each campaign  
- A list of drops you've recently claimed  

The dump is anonymized and stripped from sensitive data during creation, which means it does not contain your username, user ID, or any information that'd let someone else access your account, making it safe to upload publicly for inspection. This is usually only needed when reporting an issue in the repository, and you'd be asked to provide one.

Please note that Github may prevent you from uploading the dump file directly - if that happens, simply use a compression tool (ex. [7Zip](https://www.7-zip.org/)) to compress the file first, and it should work.

## Creating an inventory dump

To create the dump, you'll need to run the miner with the `--dump` argument to it. This can be done in one of two ways:

- Universally from a console: When entering a command to run the miner, simply add the argument at the end of the command.  
- Via shortcut on Windows: You can create a shortcut to the miner, and then edit it so that it's start path includes the argument.  

When ran with that option, the miner should open as usual, load in the inventory state, and then automatically close afterwards. Once that happens, you should be able to find a `dump.dat` file in the miner's folder, for you to upload.
