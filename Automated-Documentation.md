# Automated Documentation

## PlantUML Automated Diagram
PlantUML is a software tool used to generate system diagrams. It is an industry standard to document many different diagrams (Class and Sequence) so that other developers/engineers understand how code functions work as well as how code files connect to one another (relationships). PlantUML was utilized in this project because it looked the most functional and straight forward to use. 

The system works as soon as Springboot is ran. It executes the UMLOnStartup.java, this then executes the GenerateBackendPuml. The GenerateBackendPuml works by getting all compiled class files. It then iterates through all the class files grabbing the class file name, the type of class file, all the methods and its relationship with its super class. It writes all of this into a puml file which then creates a svg file. An svg file is created instead of a jpg or png because it shows the full scale of the exported class diagram. 

## The evidence of PlantUML in our system
GenerateBackendPuml.java:

```java
package diag;


//npm run uml
// Change to do it when the backend is ran (SpringBoot)

import net.sourceforge.plantuml.*;
import org.springframework.data.util.Pair;

import java.io.File;
import java.io.IOException;
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.*;
import java.util.stream.Stream;

import static diag.RelationType.EXTENDS;
import static diag.RelationType.IMPLEMENTS;
import static diag.RelationType.ASSOCIATION;
import static diag.RelationType.DEPENDENCY;

public class GenerateBackendPuml {

    private static final String outputFilePath = "SENG3150-Project/Documentation/diagrams/src";
    static ArrayList<String> classFiles = new ArrayList<>();

//    static Map<String, Set<String>> extendMap = new HashMap<>();
//    static Map<String, Set<String>> implementMap = new HashMap<>();
//    static Map<String, Set<String>> assoicationMap = new HashMap<>();
//    static Map<String, Set<String>> dependencyMap = new HashMap<>();

    static Map<Pair<String,String>, RelationType> relationMap = new HashMap<>();

    public static void main() {

        List<String> pkg = List.of("com.example");

        System.out.println("Generating Backend Puml");

        List<String> inputDirectory = new ArrayList<>();
        inputDirectory.add("SENG3150-Project");
        inputDirectory.add("SprintBoot-Backend");
        inputDirectory.add("demo");
        inputDirectory.add("target");
        inputDirectory.add("classes");

        Path outputPath = getRootClassDirectory(Optional.of(inputDirectory));
        System.out.println(outputPath);
        classFiles = scanClassFiles(outputPath);

        String content = generatePumlContent();
        createNewPumlFile(outputFilePath, content);
    }


    // Input: Package, Helps path to class location (auto-detects Maven/Gradle)
    // Output: Path of class directory (backend)
    private static Path getRootClassDirectory(Optional<List<String>> customDirectory) {
        Path base = Paths.get("").toAbsolutePath();
        Path compiledRoot = base;

        if (customDirectory.isPresent()) {

            for(String dircetoryName : customDirectory.get()) {
                compiledRoot = compiledRoot.resolve(dircetoryName);
            }

        }else{
            compiledRoot = Paths.get("demo", "target", "classes", "com", "example");
        }

        return compiledRoot;
    }


    // Input: Classes pathway
    // Output: Arraylist of all class file directory's
    private static ArrayList<String> scanClassFiles(Path directory) {
        ArrayList<String> classFiles = new ArrayList<>();

        try(Stream<Path> stream = Files.walk(directory)) {
            stream
                    .filter(p -> p.toString().endsWith(".class"))
                    .filter(p -> !p.getFileName().toString().contains("$"))
                    .forEach(p -> {

                        String relativePath = directory.relativize(p).toString().replace(File.separatorChar, '.');

                        String item = relativePath.substring(0, relativePath.length() - ".class".length());

                        classFiles.add(item);
                    });
        } catch (IOException e) {
            throw new RuntimeException(e);
        }


        return classFiles;
    }

    // Input: None (Uses global var list classFiles)
    // Output: string of content for puml file
    static String generatePumlContent() {
        StringBuilder sb  = new StringBuilder();

        sb.append("@startuml\n\n" +
                "skinparam dpi 600\n");

        for(String classFile : classFiles) {
            sb.append(getUmlDeclaration(classFile)).append("\n");
        }
//
//        for (var entry : extendMap.entrySet()) {
//            String parent = entry.getKey();
//            for (String child : entry.getValue()) {
//                sb.append(parent).append(" <|-- ").append(child).append("\n");
//            }
//        }
//
//        for (var entry : implementMap.entrySet()) {
//            String parent = entry.getKey();
//            for (String child : entry.getValue()) {
//                sb.append(parent).append(" <|.. ").append(child).append("\n");
//            }
//        }
//
//        for (var entry : assoicationMap.entrySet()) {
//            String parent = entry.getKey();
//            for (String child : entry.getValue()) {
//                sb.append(parent).append(" --> ").append(child).append("\n");
//            }
//        }
//
//        for (var entry : dependencyMap.entrySet()) {
//            String parent = entry.getKey();
//            for (String child : entry.getValue()) {
//                sb.append(parent).append(" ..> ").append(child).append("\n");
//            }
//        }

        for (var entry : relationMap.entrySet()) {
            Pair<String,String> pair = entry.getKey();
            RelationType relationType = entry.getValue();

            switch(relationType) {
                case EXTENDS -> sb.append(pair.getFirst()).append(" <|-- ").append(pair.getSecond()).append("\n");
                case IMPLEMENTS -> sb.append(pair.getFirst()).append(" <|.. ").append(pair.getSecond()).append("\n");
                case ASSOCIATION -> sb.append(pair.getFirst()).append(" --> ").append(pair.getSecond()).append("\n");
                case DEPENDENCY ->  sb.append(pair.getFirst()).append(" ..> ").append(pair.getSecond()).append("\n");
            }
        }



        sb.append("\n@enduml");

        return sb.toString();
    }

    // Input: String fileLocation where the fill will be made, String content which will make up whats in the file
    // Output: file creation
    private static void createNewPumlFile(String fileLocation, String content){
        try{
            Path dir = Paths.get(fileLocation);

            Files.createDirectories(dir);

            Path file = dir.resolve("backend.puml");

            Files.writeString(file, content);
        }catch(IOException e) {
            throw new RuntimeException(e);
        }
    }

    private static String getUmlDeclaration(String fqcn) {
        try {
            Class<?> clazz = Class.forName(fqcn);

            StringBuilder sb = new StringBuilder();

            if (clazz.isInterface()) {
                sb.append("interface ").append(clazz.getSimpleName()).append(" {\n");
            } else if (clazz.isEnum()) {
                sb.append("enum ").append(clazz.getSimpleName()).append(" {\n");
            } else {
                sb.append("class ").append(clazz.getSimpleName()).append(" {\n");
            }


            // Relations

            // Extends
            Class<?> superClass = clazz.getSuperclass();
            if (superClass != null && superClass != Object.class) {
                addRelation(superClass.getSimpleName(), clazz.getSimpleName(), EXTENDS);
                //extendMap.computeIfAbsent(superClass.getSimpleName(), k -> new HashSet<>()).add(clazz.getSimpleName());
                //sb.append(superClass.getSimpleName() + " <|-- " + clazz.getSimpleName()).append(" \n");
            }

            // Implements
            for (Class<?> interfaceClass : clazz.getInterfaces()) {
                addRelation(interfaceClass.getSimpleName(), clazz.getSimpleName(), IMPLEMENTS);
                //implementMap.computeIfAbsent(interfaceClass.getSimpleName(), k -> new HashSet<>()).add(clazz.getSimpleName());
                //sb.append(interfaceClass.getSimpleName() + " <|.. " + clazz.getSimpleName()).append(" \n");
            }

            // Association
            for (Field f : clazz.getDeclaredFields()) {
                Class<?> fieldType = f.getType();
                if (fieldType.getPackageName().startsWith("com.example")) {
                    addRelation(clazz.getSimpleName(), fieldType.getSimpleName(), ASSOCIATION);
                    //assoicationMap.computeIfAbsent(clazz.getSimpleName(), k -> new HashSet<>()).add(fieldType.getSimpleName());
                    //sb.append(clazz.getSimpleName() + " --> " + fieldType.getSimpleName());
                }
            }

            // Dependency
            for (Constructor<?> constructor : clazz.getDeclaredConstructors()) {
                for (Class<?> paramType : constructor.getParameterTypes()) {
                    if (paramType.getPackageName().startsWith("com.example")) {
                        addRelation(clazz.getSimpleName(), paramType.getSimpleName(), DEPENDENCY);
                        //dependencyMap.computeIfAbsent(clazz.getSimpleName(), k -> new HashSet<>()).add(paramType.getSimpleName());
                    }
                }
            }


            // Fields && Methods

            // Fields
            for (var field : clazz.getDeclaredFields()) {
                sb.append("  ").append(visibilitySymbol(field.getModifiers()))
                        .append(field.getName()).append("\n");
            }

            // Methods
            for (var method : clazz.getDeclaredMethods()) {
                if(method.isSynthetic() || method.getName().startsWith("lambda$")){
                    continue;
                }else{
                    sb.append("  ").append(visibilitySymbol(method.getModifiers()))
                            .append(method.getName()).append("()\n");
                }

            }

            sb.append("}\n");
            return sb.toString();
        } catch (ClassNotFoundException e) {
            return "// Could not load class " + fqcn + "\n";
        }
    }

    private static String visibilitySymbol(int mods) {
        if (java.lang.reflect.Modifier.isPublic(mods)) return "+";
        if (java.lang.reflect.Modifier.isPrivate(mods)) return "-";
        if (java.lang.reflect.Modifier.isProtected(mods)) return "#";
        return "~"; // package-private
    }

    static void addRelation(String from, String to, RelationType newType) {
        Pair<String,String> key = Pair.of(from, to);
        RelationType existing = relationMap.get(key);

        if (existing == null || newType.priority < existing.priority) {
            relationMap.put(key, newType); // overwrite only if stronger
        }
    }



    static void writeSvg() throws IOException {
        Path base = Paths.get("SENG3150-Project/Documentation/diagrams/src").toAbsolutePath().normalize();
        Path puml = base.resolve("backend.puml");
        Path svg  = base.resolve("backend.svg"); // or base.resolve("out/backend.svg")

        String src = Files.readString(puml);
        Files.createDirectories(svg.getParent());

        try (var os = Files.newOutputStream(svg)) {
            var reader = new SourceStringReader(src);
            reader.outputImage(os, new FileFormatOption(FileFormat.SVG));
        }
        System.out.println("Generated: " + svg);
    }


}

enum RelationType {
    EXTENDS(1),
    IMPLEMENTS(2),
    ASSOCIATION(3),
    DEPENDENCY(4);

    final int priority;
    RelationType(int p) { this.priority = p; }
}
```

UMLOnStartup.java:
```java
package diag;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;
import java.nio.file.Path;

@Component
public class UmlOnStartup implements CommandLineRunner {
    @Override
    public void run(String... args) throws Exception {

        GenerateBackendPuml.main();

        // render SVG
        GenerateBackendPuml.writeSvg();

    }
}
```

A snipit of the exported svg file containg the class diagram:
![diagram](https://drive.google.com/uc?export=view&id=1iIWofqXIQX992ndU9WlcjhnDBAtBA7sx)
reference: https://drive.google.com/file/d/1iIWofqXIQX992ndU9WlcjhnDBAtBA7sx/view?usp=sharing

## The impact of PlantUML in our system
The generated class diagram impacts our system positively. The class diagram allows outside developers to understand how our system connects all by just looking at an image. The benefits of the automation mean that when changes are made to the system, it automatically applies to the diagram; This not only saves time but also allows documentation to stay up to date.

## JavaDoc 
JavaDoc is apart of the Java Library it is a tool that generates HTML documentation whilst providing high level annotations to classes, methods, constructors, fields, and interfaces of code. JavaDoc should only be used to annotate functions that are complicated.  

JavaDoc was implemented into the backend of our system covering controllers and services. Entities and Responses were not annotated because getters and setters are self explanatory. Repositories were not annotated as well because JPA automatically does that for the generated methods. 

## The evidence of JavaDoc in our system
```java
/**
 * REST controller for managing {@link Activity} resources.
 * Provides endpoints to create, retrieve by type, update, and delete activities.
 */
@RestController
@RequestMapping("/api/activity")
public class ActivityController {

    @Autowired
    ActivityService activityService;
    @Autowired
    ActivityTypeService activityTypeService;

    /**
     * Handles HTTP POST requests to create an activity.
     * @param entity The {@link Activity} request payload that contains the name, description, peopleRequired, duration, activityType.
     * @return {@link ResponseEntity} containing a {@link CreateActivityResponse} as well as a message indicating whether creation was successful.
     */
    @PostMapping(value="/create")
    public ResponseEntity<CreateActivityResponse> createActivity(@RequestBody Activity entity){
        System.out.println("REACHED APPPROPRIATE POST MAPPING?!");
        Activity newActivity = new Activity();
        newActivity.setName(entity.getName());
        newActivity.setDescription(entity.getDescription());
        newActivity.setPeopleRequired(entity.getPeopleRequired());
        newActivity.setDuration(entity.getDuration());
        newActivity.setActivityType(activityTypeService.getDistinctByName(entity.getActivityType().getName()));

        System.out.println("Activity object created: " + newActivity.getName());

        Boolean result = activityService.createActivity(newActivity);

        if(result){
            return new ResponseEntity<>(new CreateActivityResponse(true, "Activity created successfully"), HttpStatus.OK);
        } else {
            return new ResponseEntity<>(new CreateActivityResponse(false, "Activity creation failed"), HttpStatus.OK);
        }
    }
```

```java
/**
 * The service that creates, views, modifies and deletes {@link Activity}.
 */
@Service
public class ActivityService {
    
    private final ActivityRepository activityRepository;
    private final ActivityTypeRepository activityTypeRespository;

    public ActivityService(ActivityRepository activityRepository, ActivityTypeRepository activityTypeRespository) {
        this.activityTypeRespository = activityTypeRespository;
        this.activityRepository = activityRepository;
    }

    /**
     * Creates an {@link Activity}
     * @param activity The {@link Activity} being created
     * @return {@code true} if creation succeeded; {@code false} otherwise
     */
    public boolean createActivity(Activity activity){
        CreateActivity createActivity = new CreateActivity(activityRepository);
        boolean isCreated = createActivity.createActivity(activity);
        return isCreated;
    }
```

## The impact of JavaDoc in our system
JavaDoc impacts our system posivitly because it helps developers in the system understand what classes, methods, constructors, fields, and interfaces actually do.