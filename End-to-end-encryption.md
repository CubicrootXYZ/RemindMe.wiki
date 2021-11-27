# End to end encryption

**Be aware that end to end encryption (E2EE) is currently in BETA - you are informed that data losses or other unwanted issues might appear**

## Backing keys up

It is quite essential to backup your key database in any case. If you lose the keys used for encryption chats might no longer work. 

The bot does generate a folder `data/` which you should persist (e.g. use a docker volume) and back up. The database file `data/olm.db` holds all the information for E2EE. It is a sqlite file.

## Troubleshooting

### Keys lost / Key database lost

### Messages are encrypted with the wrong key

### Messages can not be decrypted by the bot

This steps will "reset" the encryption state which might help but is not guranteed to work:

1. Stop the bot
2. Delete the `data/olm.db` file
3. Change the device ID and the device key in the `config.yml`
4. Start the bot again and wait until the logs settled (2-3 minutes usually)
5. Try to message the bot, if issues still appear continue with
6. Restart the bot once more and wait briefly
7. Try to message the bot
8. Issues still appear? Open an issue.