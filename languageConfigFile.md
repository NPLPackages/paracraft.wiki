## Language Configuration File
NPL language configuration file is used by code block in Paracraft. 
It usually contains all functions in the left help panel of code block window. 
If it is empty, it defaults to `standard NPL code block`, otherwise it will use the user-defined file in world directory.

![image](https://user-images.githubusercontent.com/94537/49916052-fd897a00-fed3-11e8-92f0-3c2524a699ab.png)
![image](https://user-images.githubusercontent.com/94537/49921115-7d6d0f80-fee7-11e8-9390-11505589d761.png)

Each code block can specify its own language configuration file, by right click the code button. 

![image](https://user-images.githubusercontent.com/94537/49914491-71278900-fecc-11e8-9e16-0c4ddf68cc02.png)

See below for how to define your own custom language configuration file in your current world directory. 
Settings are saved to each code block. We usually code custom language implementations in other code blocks as global functions and then instruct your user to code in a special code block.

![image](https://user-images.githubusercontent.com/94537/49914701-4e49a480-fecd-11e8-9ead-91068368acc2.png)

## File Specifications
The language file must be stored in a `*.npl` file. The content is a table containing all categories of functions

For example, `Hello.npl` may look like below
```lua
--[[
Title: HelloLanguage
Author(s): LiXizhi
Date: 2018/12/13
Desc: 
use the lib:
-------------------------------------------------------
-------------------------------------------------------
]]
local MyLanguage = NPL.export();
local categories = {
	{name = "Hello", text = "Hello", colour = "#0078d7", },
	{name = "Control", text = "Control", colour = "#d83b01", },
};
local all_cmds = {
-----------------------
{
	type = "Hello", 
	message0 = "Hello %1",
	arg0 = {
		{
			name = "text",
			type = "input_value",
			shadow = { type = "text", value = L"hello!",},
			text = L"hello!", 
		},
	},
	category = "Hello", 
	helpUrl = "", 
	canRun = true,
	previousStatement = true,
	nextStatement = true,
	func_description = 'Hello(%s)',
	ToNPL = function(self)
		return string.format('Hello("%s")\n', self:getFieldValue('text'));
	end,
	examples = {{desc = "say hello ", canRun = true, code = [[
say("Hello!")
wait(1)
say("")
]]}},
},
-----------------------
{
	type = "Hello2", 
	message0 = "Hello2 %1",
	arg0 = {
		{
			name = "text",
			type = "input_value",
			shadow = { type = "text", value = L"hello!",},
			text = L"hello!", 
		},
	},
	category = "Control", 
	helpUrl = "", 
	canRun = true,
	previousStatement = true,
	nextStatement = true,
	func_description = 'say(%s)',
	ToNPL = function(self)
		return string.format('say("%s")\n', self:getFieldValue('text'));
	end,
	examples = {{desc = "say hello ", canRun = true, code = [[
say("Hello!")
wait(1)
say("")
]]}},
},

};

function MyLanguage.GetCategoryButtons()
	return categories;
end
function MyLanguage.GetAllCmds()
	return all_cmds;
end
```

Basically, the file should export a table containing two functions 
- `GetCategoryButtons()`: which returns a list of all categories
- `GetAllCmds()`: which returns a list of all commands (functions)

For more information on what each of the command fields is, please refer to stand NPL code block definition files here

> https://github.com/NPLPackages/paracraft/tree/master/script/apps/Aries/Creator/Game/Code/CodeBlocklyDef

Once you have the correct file loaded for a given code block, it will use that file for all help tips in code block window when the user edits it. See below

![image](https://user-images.githubusercontent.com/94537/49916052-fd897a00-fed3-11e8-92f0-3c2524a699ab.png)

## Example Config Files
You can copy and paste these code to create your own language configuration file.

> https://github.com/NPLPackages/paracraft/tree/master/script/apps/Aries/Creator/Game/Code/CodeBlocklyDef

### With Basic Variable and Control 
This is suitable for creating single file application. 

```lua

```

