### Generic Json Parser To Read Json Context

#### How to use in a your own code
Sample Json<br>
```javascript 
{
name:'Sajitha',
id:'ST-001',
date:'2016-07-09',
age:24,
subjects:['Maths','English'],
module:{id:'MD00-CS',name:'Secure Systems'}
}
```
Defining the Map with DeserializerAdapter
```java
//============= Map of Composite Objects ============================================================
    Map<Type, Object> compositeObjectAdapterMap = new HashMap<Type, Object>();
    compositeObjectAdapterMap.put(Date.class, new DateDeserializerAdapter());
```
Json String - Instead of Json file, Json String is passed
```java
 //============= Instead of Json file, Json String is passed =========================================
    String s = "{name:'Sajitha',id:'ST-001',date:'2016-07-09',age:24,subjects:['Maths','English'],module:{id:'MD00-CS',name:'Secure Systems'}}";
```
How to use it in your application

`GsonManager.getContext(<map of composite objects>, <Json String>, <Returning Type>);`

**For Composite Objects, an adapter has to be written defining how to create an Object**
<br>Date Objects are composite Objects and so we have to introduce Date Objects to Gson. A class written implementing `java JsonDeserializer` interface is used to introduce each other.
<br>**Note:** This is for Deserialization only. And what is within the `deserialize(...)` method may vary from developer to developer.
```java
public class DateDeserializerAdapter implements JsonDeserializer<Date> {
    @Override
    public Date deserialize(JsonElement json, Type type, JsonDeserializationContext jdc) throws JsonParseException {
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
        try {
            return sdf.parse(json.getAsString());
        } catch (ParseException ex) {
            System.out.println("Exception : " + ex.getMessage());
            return null;
        }
    }
}
```