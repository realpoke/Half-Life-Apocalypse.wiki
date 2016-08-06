## There are three functions in the hook system
### The 'CreateHook' function  

The create hook function has one parameter, the hook (string) which will be created.   
`hla.CreateHook( <Type> )`
 

It must be called if you want a type of hook to work. For example,   
`hla.CreateHook( "Think" )`  
This would create the think hook so that you are able to use AddHook.  


### The 'AddHook' function  

The add hook function requires create hook to be called and has three parameters. The first two parameters are strings which is the type of hook and then the identifier for the hook. The third parameter is the function.  
`hla.AddHook( <Type>, <Name>, <Function> )`  


An example of an add hook would be,   
`hla.AddHook( "Think", "printHi", function() )
    print("Hi")
end`  


### The 'RemoveHook' function  

The third and final of the hooks function is the remove hook function, its purpose is to remove hooks that you have created. This will not undo the create hook, only the add hook.


It has two parameters, type and identifier, both of these being strings.   
`hla.RemoveHook( <Type>, <Name> )`  


An example of a remove hook would be,   
`hla.RemoveHook( "Think", "printHi" )`  