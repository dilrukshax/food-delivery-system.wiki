# Complete Spring Boot User Service with JWT Authentication Guide

## Overview

This document provides a comprehensive guide for a Spring Boot User Service that implements JWT-based authentication and authorization with role-based access control. The service supports multiple user roles (CUSTOMER, RESTAURANT_ADMIN, DELIVERY_DRIVER, SYSTEM_ADMIN) and provides secure endpoints for user management.

## Architecture Components

### 1. Security Configuration (`SecurityConfig.java`)

The security configuration is the foundation of the authentication system:

**Key Features:**
- **`@Configuration` & `@EnableWebSecurity`**: Enable Spring Security and define security rules
- **`SecurityFilterChain` Bean**: Defines route access permissions:
  - `/auth/**`, `/public/**` - Public access
  - `/admin/**` - ADMIN role required
  - `/user/**` - USER role required
- **Session Management**: Stateless configuration for JWT
- **JWT Filter Integration**: Processes and validates JWT tokens
- **Password Security**: BCrypt encoding for secure password storage

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**", "/public/**").permitAll()
                .requestMatchers("/admin/**").hasAuthority("ROLE_ADMIN")
                .requestMatchers("/user/**").hasAuthority("ROLE_USER")
                .anyRequest().authenticated())
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
}
```

### 2. User Controller (`UserController.java`)

Handles all user-related HTTP endpoints:

**Authentication Endpoints:**
- **`POST /auth/register`**: User registration
- **`POST /auth/login`**: User authentication with JWT token generation
- **`POST /auth/refresh`**: JWT token refresh

**User Management Endpoints:**
- **`GET /admin/get-all-users`**: Retrieve all users (Admin only)
- **`GET /admin/get-users/{userId}`**: Get specific user (Admin/Self)
- **`PUT /admin/update/{userId}`**: Update user details (Admin)
- **`GET /adminuser/get-profile`**: Get current user profile
- **`DELETE /admin/delete/{userId}`**: Delete user (Admin)

### 3. Data Transfer Object (`ReqRes.java`)

Unified DTO for request/response handling:

```java
public class ReqRes {
    private int statusCode;
    private String error;
    private String message;
    private String token;
    private String refreshToken;
    private String expirationTime;
    private String firstName;
    private String lastName;
    private String email;
    private String role;
    private String password;
    private User user;
    private List userList;
    // Getters and setters
}
```

### 4. User Entity (`User.java`)

JPA entity implementing Spring Security's `UserDetails`:

```java
@Entity
@Table(name = "users")
public class User implements UserDetails {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String firstName;
    private String lastName;
    private String email;
    private String password;
    private String phone;
    private String city;
    private String role;
    
    @Override
    public Collection getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_" + role));
    }
    
    @Override
    public String getUsername() {
        return email;
    }
    
    @Override
    public boolean isAccountNonExpired() { return true; }
    
    @Override
    public boolean isAccountNonLocked() { return true; }
    
    @Override
    public boolean isCredentialsNonExpired() { return true; }
    
    @Override
    public boolean isEnabled() { return true; }
}
```

### 5. JWT Authentication Filter (`JwtAuthenticationFilter.java`)

Intercepts requests to validate JWT tokens:

**Process Flow:**
1. Extract JWT from Authorization header
2. Validate token using JWTUtils
3. Set SecurityContext if valid
4. Allow request to proceed

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                  HttpServletResponse response, 
                                  FilterChain filterChain) throws ServletException, IOException {
        
        String authHeader = request.getHeader("Authorization");
        String token = null;
        String username = null;
        
        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            token = authHeader.substring(7);
            username = jwtUtils.extractUsername(token);
        }
        
        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = ourUserDetailsService.loadUserByUsername(username);
            
            if (jwtUtils.isTokenValid(token, userDetails)) {
                UsernamePasswordAuthenticationToken authenticationToken = 
                    new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
                authenticationToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authenticationToken);
            }
        }
        
        filterChain.doFilter(request, response);
    }
}
```

### 6. User Repository (`UserRepository.java`)

Spring Data JPA repository for database operations:

```java
@Repository
public interface UserRepository extends JpaRepository {
    Optional findByEmail(String email);
}
```

### 7. User Details Service (`OurUserDetailsService.java`)

Spring Security integration for user loading:

```java
@Service
public class OurUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userRepository.findByEmail(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
    }
}
```

### 8. JWT Utility (`JWTUtils.java`)

Handles JWT token operations:

**Key Methods:**
- **`generateToken(UserDetails userDetails)`**: Creates access token
- **`generateRefreshToken(Map extraClaims, UserDetails userDetails)`**: Creates refresh token
- **`isTokenValid(String token, UserDetails userDetails)`**: Validates token
- **`extractUsername(String token)`**: Extracts username from token

```java
@Component
public class JWTUtils {
    
    private String secretKey;
    private static final long EXPIRATION_TIME = 86400000; // 24 hours
    
    public String generateToken(UserDetails userDetails) {
        return Jwts.builder()
                .setSubject(userDetails.getUsername())
                .setIssuedAt(new Date(System.currentTimeMillis()))
                .setExpiration(new Date(System.currentTimeMillis() + EXPIRATION_TIME))
                .signWith(getSigninKey(), SignatureAlgorithm.HS256)
                .compact();
    }
    
    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
    }
}
```

## API Testing with Postman

### 1. User Registration

**Register Customer:**
```http
POST http://localhost:8081/api/auth/register
Content-Type: application/json

{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "password": "Password123",
    "phone": "1234567890",
    "city": "New York",
    "role": "CUSTOMER"
}
```

**Register Admin:**
```http
POST http://localhost:8081/api/auth/register
Content-Type: application/json

{
    "firstName": "Admin",
    "lastName": "User",
    "email": "admin@example.com",
    "password": "Admin123!",
    "phone": "9876543210",
    "city": "San Francisco",
    "role": "SYSTEM_ADMIN"
}
```

**Register Restaurant Owner:**
```http
POST http://localhost:8081/api/auth/register
Content-Type: application/json

{
    "firstName": "Restaurant",
    "lastName": "Owner",
    "email": "restaurant@example.com",
    "password": "Rest123!",
    "phone": "5554443333",
    "city": "Chicago",
    "role": "RESTAURANT_ADMIN"
}
```

**Register Delivery Driver:**
```http
POST http://localhost:8081/api/auth/register
Content-Type: application/json

{
    "firstName": "Delivery",
    "lastName": "Driver",
    "email": "driver@example.com",
    "password": "Driver123!",
    "phone": "7778889999",
    "city": "Boston",
    "role": "DELIVERY_DRIVER"
}
```

### 2. User Authentication

**Login as Customer:**
```http
POST http://localhost:8081/api/auth/login
Content-Type: application/json

{
    "email": "john.doe@example.com",
    "password": "Password123"
}
```

**Login as Admin:**
```http
POST http://localhost:8081/api/auth/login
Content-Type: application/json

{
    "email": "admin@example.com",
    "password": "Admin123!"
}
```

**Response Example:**
```json
{
    "statusCode": 200,
    "message": "Successfully Logged In",
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
    "expirationTime": "24 Hours",
    "role": "CUSTOMER"
}
```

### 3. Protected Endpoints

**Get User Profile:**
```http
GET http://localhost:8081/api/users/profile
Authorization: Bearer {access_token}
```

**Upload Profile Image:**
```http
POST http://localhost:8081/api/users/profile/image
Authorization: Bearer {access_token}
Content-Type: multipart/form-data

Form data:
file: [select image file]
```

**Get All Users (Admin Only):**
```http
GET http://localhost:8081/api/users?page=0&size=10&sortBy=id&direction=ASC
Authorization: Bearer {admin_access_token}
```

**Get User by ID:**
```http
GET http://localhost:8081/api/users/1
Authorization: Bearer {admin_access_token}
```

**Update User Profile:**
```http
PUT http://localhost:8081/api/users/profile
Authorization: Bearer {access_token}
Content-Type: application/json

{
    "firstName": "John",
    "lastName": "Updated",
    "phone": "1234567890",
    "city": "Updated City"
}
```

**Update User by Admin:**
```http
PUT http://localhost:8081/api/users/john.doe@example.com
Authorization: Bearer {admin_access_token}
Content-Type: application/json

{
    "firstName": "John",
    "lastName": "Admin Updated",
    "role": "RESTAURANT_ADMIN"
}
```

### 4. Token Management

**Refresh Token:**
```http
POST http://localhost:8081/api/auth/refresh-token?refreshToken={refresh_token}
```

**Logout:**
```http
POST http://localhost:8081/api/auth/logout?refreshToken={refresh_token}
```

## Best Practices and Improvements

### 1. Exception Handling

Implement centralized exception handling:

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity handleUserNotFound(UserNotFoundException ex) {
        ReqRes response = new ReqRes();
        response.setStatusCode(404);
        response.setMessage(ex.getMessage());
        return ResponseEntity.status(404).body(response);
    }
    
    @ExceptionHandler(JwtException.class)
    public ResponseEntity handleJwtException(JwtException ex) {
        ReqRes response = new ReqRes();
        response.setStatusCode(401);
        response.setMessage("Invalid or expired token");
        return ResponseEntity.status(401).body(response);
    }
}
```

### 2. Configuration Management

Make token expiration configurable:

```properties
# application.properties
jwt.expiration.time=86400000
jwt.refresh.expiration.time=604800000
jwt.secret.key=${JWT_SECRET:your-secret-key}
```

### 3. Enhanced Security

**Role Consistency:**
Ensure roles are prefixed with `ROLE_` when setting user authorities:

```java
@Override
public Collection getAuthorities() {
    return List.of(new SimpleGrantedAuthority("ROLE_" + role));
}
```

**Refresh Token Security:**
Store refresh tokens in database with expiration tracking:

```java
@Entity
public class RefreshToken {
    @Id
    private String token;
    private String userEmail;
    private LocalDateTime expiryDate;
    private boolean revoked;
}
```

### 4. CORS Configuration

Enable CORS for frontend integration:

```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOriginPatterns(Arrays.asList("*"));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}
```

### 5. Input Validation

Add validation annotations:

```java
public class ReqRes {
    @NotBlank(message = "First name is required")
    private String firstName;
    
    @Email(message = "Email should be valid")
    @NotBlank(message = "Email is required")
    private String email;
    
    @Size(min = 8, message = "Password should be at least 8 characters")
    private String password;
}
```

### 6. Logging and Monitoring

Add comprehensive logging:

```java
@Slf4j
@Service
public class UserService {
    
    public ReqRes login(ReqRes loginRequest) {
        log.info("Login attempt for user: {}", loginRequest.getEmail());
        try {
            // Login logic
            log.info("Login successful for user: {}", loginRequest.getEmail());
        } catch (Exception e) {
            log.error("Login failed for user: {}", loginRequest.getEmail(), e);
        }
    }
}
```

## Testing Strategy

### Unit Tests

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private JWTUtils jwtUtils;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void testSuccessfulLogin() {
        // Test implementation
    }
}
```

### Integration Tests

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(locations = "classpath:application-test.properties")
class UserControllerIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    void testUserRegistration() {
        // Integration test implementation
    }
}
```

## Conclusion

This Spring Boot User Service provides a robust foundation for user management with JWT authentication. The implementation follows security best practices, supports multiple user roles, and provides comprehensive API endpoints for user operations. The modular design allows for easy extension and maintenance while ensuring security and scalability.

Key features include:
- Secure JWT-based authentication
- Role-based access control
- Comprehensive user management
- RESTful API design
- Extensible architecture
- Production-ready security configuration

Remember to customize the configuration based on your specific requirements and always test thoroughly in different environments before deployment.