# Change AuthServiceImpl class
## Change login method
1. Inject jwtTokenProvider
```java
    private JwtTokenProvider jwtTokenProvider;

    public AuthServiceImpl(AuthenticationManager authenticationManager,
                           UserRepository userRepository,
                           RoleRepository roleRepository,
                           PasswordEncoder passwordEncoder,
                           JwtTokenProvider jwtTokenProvider) {
        this.authenticationManager = authenticationManager;
        this.userRepository = userRepository;
        this.roleRepository = roleRepository;
        this.passwordEncoder = passwordEncoder;
        this.jwtTokenProvider = jwtTokenProvider;
    }
```
2. Change login() method to return JWT token:
```java
    public String login(LoginDto loginDto){
        Authentication authentication = authenticationManager.authenticate(new UsernamePasswordAuthenticationToken(
                loginDto.getUsernameOrEmail(), loginDto.getPassword()));

        SecurityContextHolder.getContext().setAuthentication(authentication);

        // get the token
        String token = jwtTokenProvider.generateToken(authentication);

        return token;
    }
```
# Change AuthController
## authenticateUser method to return jwtAuthResponse
```
    @PostMapping(value = {"/signin", "/login"})
    public ResponseEntity<JWTAuthResponse> authenticateUser(@RequestBody LoginDto loginDto){
        String token = authService.login(loginDto);
        JWTAuthResponse jwtAuthResponse = new JWTAuthResponse(token);
        return new ResponseEntity<>(jwtAuthResponse, HttpStatus.OK);
    }
```
# Testing login API and see the JWT in output
# Use JWT token to test the endpoint security