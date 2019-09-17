# General Structure
A standard psidex repository looks something like this:

```
.                                  
├── index.json                                    
├── json                           
│   ├── foo.json                                
│   ├── bar.json                           
│   └── baz.json                                 
└── packages                                      
    ├── rolling                                   
    │   └── foo.zip                            
    └── stable                            
        ├── bar.zip                     
        └── baz.zip
```

(For convenience, json files are stored under the `json` folder, and packages seperated into `rolling` and `stable` branches.)

## index.json

The Main Index File (`index.json`), is a list of all available packages in the repository:

```json
{
    "meta_version": "1.0.0",
    "name": "1337boi's server",
    "website": "https://github.com/1337boi/placeholder-index",
    "scripts": {
        "foo": {
            "meta_url": "https://raw.githubusercontent.com/1337boi/placeholder-index/master/json/foo.json",
            "type": "script",
            "branch": "stable"
        },
        "bar": {
            "meta_url": "https://raw.githubusercontent.com/1337boi/placeholder-index/master/json/bar.json",
            "type": "script",
            "branch": "stable"
        },
        "baz": {
            "meta_url": "https://raw.githubusercontent.com/1337boi/placeholder-index/master/json/baz.json",
            "type": "script",
            "branch": "stable"
        }
    }
}
```

`meta_version` represents the version of the index, `scripts` is a dictionary of packages, and the rest of the top-level keys are self-explanatory.

`meta_url` contains a direct(i.e, raw) URL to the definition file for that package.

Note that each package has a `type` and a `branch`; this makes it easier to search for packages. Both keys are optional as your repository may only contain one branch, and psilib will default to installing packages to the script-folder if the type is not specified.

## script.json

What a Script Definition File should look like (`script.json`):

```json
{
    "meta_version": "1.0.1",
    "name": "foo",
    "type": "script",
    "branch": "stable",
    "author": "1337boi",
    "email": "1337boi@gmail.com",
    "website": "https://github.com/1337boi",
    "description": "some placeholder text",
    "releases": [
        {
            "version": "1.0.0"
            "url": "https://raw.githubusercontent.com/1337boi/placeholder-index/master/packages/stable/foo.zip"
        }
    ]
}
```

Most of the fields here are self-explanatory, except for `releases`.
It contains a list of releases for that package, sorted by semantic version, as well as direct download links to the package itself.

Multiple packages can also share the same definition file:

```json
{
    {
        "meta_version": "1.0.1",
        "name": "foo",
        "type": "script",
        "branch": "stable",
        "author": "1337boi",
        "email": "1337boi@gmail.com",
        "website": "https://github.com/1337boi",
        "description": "some placeholder text",
        "releases": [
            {
                "version": "1.0.0"
                "url": "https://raw.githubusercontent.com/1337boi/placeholder-index/master/packages/stable/foo.zip"
            }
        ]
    },
    {
        "meta_version": "1.0.1",
        "name": "bar",
        "type": "script",
        "branch": "stable",
        "author": "1337boi",
        "email": "1337boi@gmail.com",
        "website": "https://github.com/1337boi",
        "description": "some placeholder text",
        "releases": [
            {
                "version": "1.0.0"
                "url": "https://raw.githubusercontent.com/1337boi/placeholder-index/master/packages/stable/bar.zip"
            }
        ]
    }
}
```

