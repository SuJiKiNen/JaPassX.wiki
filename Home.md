###HOW TO　USE IT
JaPassX don't use standard Processing library template,you have to manual make it work with Processing.In windows,you can put the jar file in "C:\Users\YourUserName\Documents\Processing\libraries\JaPassX\library"
if the folder not exist,create it,or you can just drop the jar file to your sketch.

###NO PLAN CURRENTLY
1,caculate text metrics include scaleX,scaleY from ASS File.

### NOTICE
1,even parser support space value which set by ass style,Processing don't have a way to control text space,but you can still do spacing with per character,this would be a little annoying.

### SOME KNOWN ISSUES
1,while Processing scaling text gradually,the Character shakes.
2,some Japanese font are not support,text will overlap,you can preview the font render result through Processing Create font tool.

### TIPS
1,you can drop ass file to your sketch,then use dataPath to load ass file.
```
Ass ass = null;
Line [] lines = null;

void setup(){
  ass = AssParser.parseFile(DataPath("filename.ass"));
  lines = ass.getLines();
}
