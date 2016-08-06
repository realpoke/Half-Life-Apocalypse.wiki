### Clientside and Serverside Environments
The Hook System has two environments that it is ran in, the Clientside Environment and the Serverside Environment.  
When running a hook in the Clientside Environment you must add Client onto the end of the function name, e.g.
`hla.CreateHookClient( <Type> )`   

When you are running a hook in the Serverside Environment you must add Server onto the end of the function name e.g.
`hla.CreateHookServer( <Type> )`  



### The 'CreateHook' function  

The create hook function has one parameter, the hook (string) which will be created.   
`hla.CreateHookClient( <Type> )`  
`hla.CreateHookServer( <Type> )`  
 

It must be called if you want a type of hook to work. For example,   
`hla.CreateHookClient( "Think" )`  
`hla.CreateHookServer( "Think" )`
This would create the think hook so that you are able to use AddHook.  



### The 'AddHook' function  

The add hook function requires create hook to be called and has three parameters. The first two parameters are strings which is the type of hook and then the identifier for the hook. The third parameter is the function.  
`hla.AddHookClient( <Type>, <Name>, <Function> )`  
`hla.AddHookServer( <Type>, <Name>, <Function> )`  


An example of an add hook would be,   
`hla.AddHookClient( "Think", "printHi", function() )
    print("Hi")
end`  
`hla.AddHookServer( "Think", "printHi", function() )
    print("Hi")
end`  



### The 'RemoveHook' function  

The third and final of the hooks function is the remove hook function, its purpose is to remove hooks that you have created. This will not undo the create hook, only the add hook.


It has two parameters, type and identifier, both of these being strings.   
`hla.RemoveHookClient( <Type>, <Name> )`  
`hla.RemoveHookServer( <Type>, <Name> )`  


An example of a remove hook would be,   
`hla.RemoveHookClient( "Think", "printHi" )`  
`hla.RemoveHookServer( "Think", "printHi" )`  