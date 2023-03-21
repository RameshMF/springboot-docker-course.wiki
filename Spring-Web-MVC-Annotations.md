# @Controller, @ResponseBody and @RequestMapping
```
package net.javaguides.springboot.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import java.util.HashMap;
import java.util.Map;

@Controller
@ResponseBody
public class MyController {

    @RequestMapping("/hello-world")
   // @ResponseBody
    public String helloWorld(){
        return "Hello World!";
    }

    @RequestMapping("/json")
    //@ResponseBody
    public Map<String, String> json(){
        Map<String, String> map = new HashMap<>();
        map.put("key1", "value1");
        map.put("key2", "value2");
        return map;
    }
}
```
# @RestController
```
package net.javaguides.springboot.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

import java.util.HashMap;
import java.util.Map;

@RestController
public class MyController {

    @RequestMapping("/hello-world")
   // @ResponseBody
    public String helloWorld(){
        return "Hello World!";
    }

    @RequestMapping("/json")
    //@ResponseBody
    public Map<String, String> json(){
        Map<String, String> map = new HashMap<>();
        map.put("key1", "value1");
        map.put("key2", "value2");
        return map;
    }
}
```
# @RequestMapping Annotation
## @RequestMapping Annotation with Class
```
@RestController
@RequestMapping("/api")
public class MyController {
}
```
## @RequestMapping Annotation with Multiple URLs
```
    @RequestMapping(value = {"/json", "/map"}, method = RequestMethod.GET)
    //@ResponseBody
    public Map<String, String> json(){
        Map<String, String> map = new HashMap<>();
        map.put("key1", "value1");
        map.put("key2", "value2");
        return map;
    }
```

# @GetMapping 
1. Show using @RequestMapping
2. @GetMapping with Multiple URLs
3. @GetMapping with produces
4. In real-time projects how we use it

# MyController
```java
package net.javaguides.springboot.controller;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;

@RestController
@RequestMapping("/api")
public class MyController {

    @RequestMapping("/hello-world")
   // @ResponseBody
    public String helloWorld(){
        return "Hello World!";
    }

//    @RequestMapping(value = {"/json", "/map"}, method = RequestMethod.GET)
//    //@ResponseBody
//    public Student getStudent(){
//        Student student = new Student();
//        student.setId(1);
//        student.setFirstName("Ramesh");
//        student.setLastName("Fadatare");
//        return student;
//    }

//    @RequestMapping(value = "/student",
//            method = RequestMethod.GET,
//            headers = "name=ramesh"
//    )
//    //@ResponseBody
//    public Student getStudent(){
//        Student student = new Student();
//        student.setId(1);
//        student.setFirstName("Ramesh");
//        student.setLastName("Fadatare");
//        return student;
//    }

    //@RequestMapping(value = "/student", method = RequestMethod.GET)
    @GetMapping(value = {"students", "default"},
            produces = MediaType.APPLICATION_JSON_VALUE
    )
    //@ResponseBody
    public Student getStudent(){
        Student student = new Student();
        student.setId(1);
        student.setFirstName("Ramesh");
        student.setLastName("Fadatare");
        return student;
    }

    @PostMapping(value = "/students", consumes = { MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<Student> saveStudent(@RequestBody Student student){
        System.out.println(student.toString());
        return new ResponseEntity<>(student, HttpStatus.CREATED);
    }

    @PutMapping("/students/{id}")
    public Student updateStudent(
            @PathVariable int id,
            @RequestBody Student student){
        student.setId(id);
        System.out.println(student.toString());
        return student;
    }

    @DeleteMapping("/students/{id}")
    public String deleteStudent(@PathVariable String id){
        System.out.println(id);
        return "Student deleted successfully!";
    }
}
```

