##  Welcome to the PA project wiki!
(part 2)
If your looking for a library to produce data in JSON format that, in its simplest form, can instantiate objects from the library and serialize to text, and allow the possibility to derive JSON from objects, and the process can be adapted via annotations on the classes of those objects you're in the right place.

### How to develop plugins?
The first thing you need to do is to create a class for the new plugin implementing the PlugInSetup interface:

        open class FirstPlugIn : PlugInSetup {

After everything is created inside the class, just input `Viewer.plugin=FirstPlugIn` into the `di.properties` and run the _injector_.

# 

created by _Rebeca Mendes_ (nº82492)