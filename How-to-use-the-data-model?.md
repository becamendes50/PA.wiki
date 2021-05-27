##  Welcome to the PA project wiki!
(part 1)
If your looking for a library to produce data in JSON format that, in its simplest form, can instantiate objects from the library and serialize to text, and allow the possibility to derive JSON from objects, and the process can be adapted via annotations on the classes of those objects you're in the right place.

### How to use the data model?
First you have to create the root of the tree with: 

        private var object1 = JSONObject(map1)

To add objects all you have to do is, for exemple:
 
        val map2 = HashMap<String, JSONValue>()
        val firstValue = JSONObject(map2)
        object1.addValue("first", firstValue)

        var array1 :ArrayList<JSONValue> = arrayListOf()
        var secondValue = JSONArray(array1)
        val string1 = JSONString("Hello")
        secondValue.addValue(string1)
        object1.addValue("second", secondValue)

        val fourthValue = JSONBoolean(false)
        object1.addValue("fourth", fourthValue)

        val fifthValue = JSONNumber(1234)
        object1.addValue("fifth", fifthValue)

It is now possible to serialize by using:

        val jsonCentral = JSONCentral()
        jsonCentral.testValues()
        jsonCentral.serializeJSON(jsonCentral.getRoot())

and also perform searches like:

        val query :(JSONValue) -> Boolean = {v -> (v is JSONObject && v.getMap().size > 0)}
        val searcher = JSONSearcher(query)
        object1.accept(searcher)
        searcher.returnQuery()

# 

created by _Rebeca Mendes_ (nº82492)