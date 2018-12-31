# Creating Packs

Packs can easily be created by anyone with no programming required (Except some understanding of java programming).

## Mod Packs

Mod Packs are packs that modify/add/remove locations.  
They change the basic functionality of the game.

`name` is the name of the location.

`interfaces` array is an array of the locations that are displayed. They are displayed in order of appearance in the file.

`choices` array is an array of all the choices the user can make at the location. It is possible (and very likely) that not all choices will be available at once because the requirements determine if the choice is available. If all requirements of a choice return `true`, then the choice is available to the player. Each choice has a name that the player inputs, a description of what it does, how to use the choice, and its own array of methods that are executed when the choice is chosen. Each method corresponds to a method name in the source code. The class is the class that the method is located in. The field is the instance that the method is acted upon. The field is not required. Each method has its own set of default arguments and argument types. The argument types reflect the types of the arguments used in the method and in the default arguments. the arguments and argumentTypes array do not have to match. All extra arguments the user gives are appended to the arguments of the methods while the game is running. There can be as many methods as you like.

Each `requirement` of the choices has its own class, method, field, arguments, and argumentTypes. These work just like the methods of the choices, except that the player does not input arguments. You can have as many as you like.

Each `premethod` of the location has its own class, method, field, arguments, and argumentTypes. These work just like the requirements except that they executed when the user goes to the location.

You should invest some time in learning the json syntax so that nothing messes up. The syntax is very simple.

Example:

```json
{
    "name" : "name",

    "interfaces" : [

        "interface name",
        "another interface name"

    ],

    "choices" : [

        {
            "name" : "choicename",
            "description" : "desc",
            "usage" : "usage",
            "methods" : [

                {
                    "method" : "methodNameInCode",
                    "class" : "classname",
                    "field" : "fieldNameInCode",
                    "arguments" : [

                        "a string",
                        "237"

                    ],
                    "argumentTypes" : [

                        "0",
                        "1"

                    ]
                },

                {
                    "method" : "anotherMethodNameInCode",
                    "class" : "classname",
                    "field" : "fieldNameInCode",
                    "arguments" : [

                        "another string",
                        "232"

                    ],
                    "argumentTypes" : [

                        "0",
                        "1"

                    ]
                }
            ],

            "requirements" : [

                {
                    "method" : "anotherMethodNameInCode",
                    "class" : "classname",
                    "field" : "fieldNameInCode",
                    "arguments" : [

                        "another string",
                        "232"

                    ],
                    "argumentTypes" : [

                        "0",
                        "1"

                    ]
                }
            ]
        }
    ],
    "premethods" : [

        {
            "method" : "methodNameInCode",
            "class" : "classname",
            "field" : "fieldNameInCode",
            "arguments" : [

                "a string",
                "237"

            ],
            "argumentTypes" : [

                "0",
                "1"

            ]
        },

        {
            "method" : "anotherMethodNameInCode",
            "class" : "classname",
            "field" : "fieldNameInCode",
            "arguments" : [

                "another string",
                "232"

            ],
            "argumentTypes" : [

                "0",
                "1"

            ]
        }
    ]
}
```



## Interface Packs

Interface Packs are packs that modify/add/remove interfaces.  
They change the look and feel the of the game.

## Enemy Packs

Enemy Packs are packs that modify/add/remove enemies.
They change the fights in the game.