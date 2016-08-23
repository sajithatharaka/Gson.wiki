### Generic Java Pojo Parser To Output Json String

#### How to use in a your own code

Sample POJO<br>

```java
    Module m = Modules.create("MD00-CS", "Secure Systems");
    List<String> subjects = new ArrayList<>();
    subjects.add("English");
    subjects.add("Maths");

    Student s = new Student();
    s.setAge(24);
    s.setDate(new Date());
    s.setId("001");
    s.setName("Sajitha");
    s.setModule(m);
    s.setSubjects(subjects);
```
Defining the Map with SerializerAdapter

```java
//============= Map of Composite Objects ============================================================
    Map<Type, Object> compositeObjectAdapterMap = new HashMap<Type, Object>();
    compositeObjectAdapterMap.put(Date.class, new DateSerializerAdapter());
```
How to use it in your application

```java
    GsonSerilaizeManager.getContext(<map of composite objects>, <Java Object>,<isPrettyPrinting>);
```

**For Composite Objects, an adapter has to be written defining how to generate json string from java object**
<br>Date Objects are composite Objects and so we have to introduce Date Objects to Gson. A class written implementing `java JsonSerializer` interface is used to introduce each other.
<br>**Note:** This is for Serialization only. 

```java
public class DateSerializerAdapter implements JsonSerializer<Date> {

    @Override
    public JsonElement serialize(Date t, Type type, JsonSerializationContext jsc) {
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
        //======== Creating a JsonObject and Assigning the date value=======
        final JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("date", sdf.format(t));
        //==================================================================
        return jsonObject;

    }
}
```