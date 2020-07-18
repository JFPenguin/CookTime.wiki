# Servidor
## Utilización de función hash _MD5_ para codificar las contraseñas de los usuarios.
Se solicitó la implementación de este algoritmo existente para simular un servicio de encriptación con la información delicada de los usuarios.
Esto se integró a la solución adaptando las funciones hash para que cuando un Usuario publica su información de inicio, o la modifica, el servidor se encargue de automáticamente guardar el dato luego de haberlo pasado por la función hash, de medida que únicamente se muestra en las "bases de datos" del servidor, como la versión hasheada de las claves.
el manejo automático de las contraseñas se realiza de la siguiente manera:
```java
    @POST
    @Path("createUser")
    public void createUser(User user, @QueryParam("uniqueID") boolean uniqueID) throws NoSuchAlgorithmException {
        System.out.println("new user!");
        System.out.println("name: " + user.fullName() + " email: " + user.getEmail() + " password: " + user.getPassword() + " age: " + user.getAge());
        if (Initializer.isGUIOnline()) {
            Initializer.getServerGUI().printLn("new user!");
            Initializer.getServerGUI().printLn("name: " + user.fullName() + "\nemail: " + user.getEmail() + "\npassword: " + user.getPassword() + "\nage: " + user.getAge());
        }
        user.setPassword(hashPassword(user.getPassword()));
        UserRepo.addUser(user);
    }
``` 
y en la llamada de la función de `hashPassword()` es donde se utiliza la función existente (denotando que no es una función ideada por los integrantes del equipo de trabajo, más bien, un algoritmo ya conocido), contemplada en el siguiente bloque:
```java
    public static String hashPassword(String password) throws NoSuchAlgorithmException {
        MessageDigest md = MessageDigest.getInstance("MD5");
        md.update(password.getBytes());
        byte[] b = md.digest();
        StringBuilder sb = new StringBuilder();
        for(byte b1 : b){
            sb.append(Integer.toHexString(b1 & 0xff));
        }
        return sb.toString();
    }
```

## Creación de Recetas.
Este algoritmo utiliza notaciones de _REST_ para que sea utilizado desde el Cliente para crear recetas. con la notación de `@POST`y `@Path("createRecipe")` se utiliza el método que se encuentra bajo estas para que el enlace de la REST API consuma este método una vez que se implementa la creación de recetas en el Cliente. Con estas notaciones, el enlace que se utiliza consta de `localhost:8080/CookTime_war/cookAPI/resources/createRecipe`
Un bloque del código de este método es el siguiente:
```java
    @POST
    @Path("createRecipe")
    public void createRecipe(Recipe recipe){
        System.out.println("Starting");
        int i = random.nextInt(999) + 1;
        while (RecipeRepo.checkId(i)) {
            System.out.println(i);
            i = random.nextInt(999) + 1;
        }
        recipe.setId(i);
    ...
    }
```
Para asignar el ID de una receta, se genera un número aleatorio entre 1 y 1000, esto se ideó en conjunto con el hecho de que no se van a integrar o crear más de 1000 recetas dentro del servidor. Igualmente, en caso de que esto fuera a modificarse, bastaría con aumentar el alcance del generador de números. Este número generado, posteriormente, se revisa con el archivo del árbol en el que se almacenan las recetas, para verificar que ninguna tenga un número de ID duplicado.

```java
    ...
    SinglyList<Recipe> recipeList = new SinglyList<>();
        for (int j:user.getRecipeList()){
            Recipe recipeTmp = RecipeRepo.getRecipe(j);
            recipeList.add(recipeTmp);
        }
        Sorter.insertionSort(recipeList);

        System.out.println(user.getRecipeList().toString());
        recipeList.print();
        SinglyNode tmp = recipeList.getHead();
        user.getRecipeList().clear();
        System.out.println(user.getRecipeList().toString());
        while (tmp!=null){
            System.out.println("While 1");
            Recipe recipeTmp = (Recipe) tmp.getData();
            user.addRecipe(recipeTmp.getId());
            tmp =(SinglyNode) tmp.getNext();
        }
    ...
    }
```
En el bloque anterior, se agregan las recetas a una Lista Simplemente Enlazada, `SinglyList<>`para luego usar el método de `InsertionSort()` que ordena las recetas según su fecha de creación, y estas se mantienen referenciadas dentro de los atributos de cada usuario en sus recetas creadas, usando el ID único de cada receta.

## Conversión de los archivos para mantener la información fuera de Run Time y facilitar la comunicación a través de los métodos REST.
Este algoritmo toma objetos y los escribe en formatos `JSON`(_JavaScript Object Notation_) o `.txt`, el archivo al que se escribe se especifica en uno de los parámetros del método `writeData()`. Debe existir el archivo al que escribe.
```java
public class DataWriter<T>{

    public void writeData(T data, String path) {
        ObjectMapper objectMapper = new ObjectMapper();
        StringWriter stringWriter = new StringWriter();
        JSONParser jsonParser = new JSONParser();

        String dataString;

        try {
            dataString = objectMapper.writeValueAsString(data);
            String absolutePath = new File(path).getAbsolutePath();
            FileWriter file = new FileWriter(absolutePath);
            file.write(dataString);
            file.flush();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
# Cliente