###HOW TO USE IT
JaPassX don't use standard Processing library template,you have to manual make it work with Processing.In windows,you can put the jar file in "C:\Users\YourUserName\Documents\Processing\libraries\JaPassX\library"
if the folder not exist,create it,or you can just drop the jar file to your sketch.

###NO PLAN CURRENTLY
1,caculate text metrics include scaleX,scaleY from ASS File.

### SOME KNOWN ISSUES
1,while Processing scaling text gradually,the Character shakes.

2,some Japanese font are not support,text will overlap,you can preview the font render result through Processing Create font tool.

### TIPS
1,you can drop ass file to your sketch,then use dataPath to load ass file.
```
ASS ass = null;
Line [] lines = null;

void setup(){
  ass = ASSParser.parseFile(DataPath("filename.ass"));
  lines = ass.getLines();
}
```

2,JapassX all time unit are base on the frame,which means that the first frame is zero,it start time is 0,and end time will be 1,but this is in format [0,1),so you can use this way to judge current frame wheather in range of line,syl,char.
```
if(frameCount-1>=line.startTime && frameCount-1<line.endTime) {
    do something here.
}
```

notice that Processing frameCount start with 1.

or you can use time shift function to shift the time
```
Time.shift(ass,-ass.lines.get(0).startTime+1) 
```
3,even parser support space value which set by ass style,Processing don't have a way to control text space,but you can still do spacing with per character,this would be a little annoying.

4,use PGraphics to create rgba image sequence,basic writing frame.
```
ASS ass = ASSParser.parseFile(filename);
PGraphics pg;

void setup(){
  pg = createGraphics(ass.meta.width, ass.meta.height);
  size(ass.meta.width, ass.meta.height);
  frameRate(ass.meta.frameRate);
  pg.beginDraw();
  pg.noStroke();
  pg.background(0,0);
  pg.endDraw();
}

void draw(){
  pg.save(filename);
}
```
5,the images saved with black background,you can use After Effects to replace it with a transparent background,
there is a lot tutorials,Google for it.