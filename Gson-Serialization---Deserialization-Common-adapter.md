#### A common adapter class can be defined implementing both `JsonSerializer` and `JsonDeserializer` interfaces together
```java
public class DateAdapter implements JsonSerializer<Date>, JsonDeserializer<Date> {

    @Override
    public JsonElement serialize(Date t, Type type, JsonSerializationContext jsc) {
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
        //======== Creating a JsonObject and Assigning the date value=======
        final JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("date", sdf.format(t));
        //==================================================================
        return jsonObject;

    }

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
