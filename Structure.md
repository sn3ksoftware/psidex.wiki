# About the psidex system

The psidex system has a few features, like:
* A decentralised repository system, where the package authors are also the repo maintainers(of their own packages).
* Schemes can be added to psiman, depending on the repo host. You might even be able to use non-conventional methods (like Google Drive) to host repos in this system!
* Their repos/packages appear as minimal entries to the main index.json file. From there, psiman will seek out the package through the listings.
* Easy package management, where entries for dependencies/description/author are stored in one file.
For an example of the main index.json file in the [psidex](https://github.com/sn3ksoftware/psidex) repo, here it is (copied from ywangd’s spec):
```json
{
    "meta_version": "1.0",
    "name": "Pythonista Script Index",
    "website": "https://github.com/...",

    "scripts": {
        "A_script": {
            "meta_url": "https://github.com/person/repo/info.json",
        },

        "B_script": {
            "meta_url": "https://github.com/someone/somerepo/info.json#B_script",
        }
    }
    
}
```
`meta_version` contains the version number (set according to semantic versioning) of the main index file;
and `meta_url` containing the location of the script sub-index file (for every script entry).
This way, part of the repo management is pushed to the package authors, making it easier to update
their packages regularly.

Then, there is the Script sub-index file (package/script.json):
```json
{
    "meta_version": "1.0",  
    "name": "An awesome script",
    "author": "First Last",
    "email": "email@test.com",
    "website": "https://...",
    "description": "he is too awesome",

    "releases": [ 
        {
            "version": "1.0", 
            "url": "https://.../a_script.py"
        },

        {
            "version": "2.0", 
            "url": "https://.../a_script.zip”
        },
    ]
}
```
As you can see, there is _vastly_ more infomation stored here.
This includes more info on a specific package (author, desc., versions available, etc.)
Also note that this script sub-index also has a semantic version number(for the json file), which allows for
parsing to be done diffrently based on the version number.