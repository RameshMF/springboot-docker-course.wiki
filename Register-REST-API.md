# SignupDto
```java
package com.springboot.blog.payload;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Setter
@Getter
@NoArgsConstructor
@AllArgsConstructor
public class SignUpDto {
    private String name;
    private String username;
    private String email;
    private String password;
}
```
# Change AuthService
```java
    String register(SignUpDto signUpDto);
```
# Change AuthServiceImpl
First, inject below dependencies:
```java
    private UserRepository userRepository;
    private RoleRepository roleRepository;
    private PasswordEncoder passwordEncoder;

    public AuthServiceImpl(AuthenticationManager authenticationManager,
                           UserRepository userRepository,
                           RoleRepository roleRepository,
                           PasswordEncoder passwordEncoder) {
        this.authenticationManager = authenticationManager;
        this.userRepository = userRepository;
        this.roleRepository = roleRepository;
        this.passwordEncoder = passwordEncoder;
    }
```
```java
    @Override
    public String register(SignUpDto signUpDto){

        // add check for username exists in a DB
        if(userRepository.existsByUsername(signUpDto.getUsername())){
            throw new BlogAPIException(HttpStatus.BAD_REQUEST, "Username is already registered!");
        }

        // add check for email exists in DB
        if(userRepository.existsByEmail(signUpDto.getEmail())){
            throw new BlogAPIException(HttpStatus.BAD_REQUEST, "Email is already registered!");
        }

        // create user object
        User user = new User();
        user.setName(signUpDto.getName());
        user.setUsername(signUpDto.getUsername());
        user.setEmail(signUpDto.getEmail());
        user.setPassword(passwordEncoder.encode(signUpDto.getPassword()));

        Set<Role> roleArr = new HashSet<>();
        roleArr.add(roleRepository.findByName("ROLE_USER").orElse(null));
        user.setRoles(new HashSet<>(roleArr));

        userRepository.save(user);

        return "User registered successfully!.";

    }
```
# Change AuthController
```java
    @PostMapping(value = {"/signup", "/register"})
    public ResponseEntity<?> registerUser(@RequestBody SignUpDto signUpDto){
        return new ResponseEntity<>(authService.register(signUpDto), HttpStatus.OK);
    }
```
# Test using Postman client
- Register with user
- Signin with registered user