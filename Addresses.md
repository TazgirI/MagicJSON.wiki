## Statement

Every [[Statement]] will be stored at an address so it can be executed from just a string, this address will always be **"namespace:path/file"** 
where: 

("data location" refers to "data/namespace/magicjson/statement/")

- namespace is your mod or datapack's id 
- path is any folders within the data location leading up to your file
- file is the .txt containing the statement

- path is not required, .txt directly within the data location will become "namespace:file"
- Subfolders within subfolders within etc are supported so "namespace:path/path/path/path/file" is valid 

## Subscribe

Subscription addresses are not stored but are instead used to match the file structure to find lists of Statements to be triggered at certain times. 

Subscription addresses are stored in "data/namespace/magicjson/subscribe/" and will either be the name of a root .json or a path followed by a .json for each sub event i.e. "data/namespace/magicjson/subscribe/LivingDamage/(Pre/Post).json" for LivingDamage's sub events.

File and path names must match exactly for discovery by the built in SubscriptionFetcher