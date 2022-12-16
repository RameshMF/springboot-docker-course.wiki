# 1. Autowire UserDetailsService in SecurityConfig
```
    @Autowired
    private UserDetailsService userDetailsService;
```
# 2. Configure AuthenticationManager bean
```
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration authenticationConfiguration) throws Exception {
        return authenticationConfiguration.getAuthenticationManager();
    }
```
# 3. PasswordEncoderGenerator
```
package com.springboot.blog.utils;

import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

public class PasswordEncoderGenerator {
    public static void main(String[] args) {
        PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
        System.out.println(passwordEncoder.encode("ramesh"));
        System.out.println(passwordEncoder.encode("admin"));
    }
}
```
# Test both the users using postman