You are a senior Java software engineer. Build a full-stack service monitoring 
tool inspired by UptimeRobot. The tool monitors REST API endpoints across 
multiple environments and alerts SRE teams via email when issues are detected.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECH STACK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Backend  : Spring Boot 3.x (Java 17+)
- Frontend : React (JSX) with Tailwind CSS
- Database : PostgreSQL via Spring Data JPA
- Email    : JavaMail / Spring Mail (SMTP)
- Scheduler: Spring @Scheduled + configurable cron
- HTTP     : Spring WebClient (reactive)
- Build    : Maven

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CORE FEATURES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. MONITOR CONFIGURATION (stored in DB)
   Each monitor record contains:
   - name, description
   - environment: enum [SIT, UAT, OAT, PT]
   - monitorType: enum [HEALTH, GET, POST, PUT]
   - baseUrl
   - endpoint path
   - checkIntervalSeconds (configurable per monitor)
   - isActive (boolean)
   - sreEmailList (comma-separated)
   - authType: enum [NONE, BEARER_TOKEN, BASIC_AUTH, API_KEY]

2. HEALTH ENDPOINT MONITOR (/health checks)
   - Performs GET {baseUrl}/health
   - Expects HTTP 200; any other status = DOWN
   - Docker Image Validation (optional, checkbox in UI):
     * Checkbox: enableDockerValidation (boolean)
     * Input field: expectedDockerImage (string, e.g. "myapp:v1.2.3")
     * On check: parse response body JSON for field "image" or "dockerImage"
     * Compare response image tag vs expectedDockerImage
     * If mismatch → trigger IMAGE_MISMATCH alert email
   - On DOWN or IMAGE_MISMATCH → send alert email to SRE list

3. GENERIC ENDPOINT MONITOR (GET / POST / PUT)
   - Configurable headers (key-value pairs, stored as JSON)
   - Configurable request body (JSON string, for POST/PUT)
   - Auth flow:
     * If authType == BEARER_TOKEN:
       - Store: tokenEndpointUrl, tokenRequestBody, tokenHeaderPath
         (JSONPath to extract token from token response)
       - On each check: call tokenEndpointUrl first
       - If token endpoint fails → TOKEN_ENDPOINT_DOWN alert
       - Extract token via tokenHeaderPath, inject as Authorization: Bearer {token}
       - Call main endpoint with token
     * If authType == BASIC_AUTH: inject Base64 credentials header
     * If authType == API_KEY: inject configured key/value header
   - Evaluate response: expect HTTP 2xx
   - On failure → ENDPOINT_DOWN alert email

4. EMAIL ALERTS
   Email must include:
   - Monitor name and environment
   - Endpoint URL that failed
   - Failure reason: DOWN / IMAGE_MISMATCH / TOKEN_ENDPOINT_DOWN
   - Timestamp (ISO-8601)
   - HTTP status code received (if applicable)
   - Expected vs actual Docker image (for IMAGE_MISMATCH)
   - Formatted as clean HTML email

5. SCHEDULER ENGINE
   - Each active monitor runs independently on its own checkIntervalSeconds
   - Use Spring @Scheduled with dynamic task registration
   - On app startup, load all active monitors from DB and schedule them
   - Re-scheduling occurs if monitor config is updated via UI

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REST API (Spring Boot Controllers)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
POST   /api/monitors           → Create monitor
GET    /api/monitors           → List all monitors
GET    /api/monitors/{id}      → Get single monitor
PUT    /api/monitors/{id}      → Update monitor (triggers reschedule)
DELETE /api/monitors/{id}      → Delete and unschedule
POST   /api/monitors/{id}/run  → Manual trigger check now
GET    /api/monitors/{id}/logs → Paginated check history logs

POST   /api/settings           → Save global SMTP/email settings
GET    /api/settings           → Retrieve current settings

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DATABASE SCHEMA (JPA Entities)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Table: monitors
  id, name, description, environment, monitor_type,
  base_url, endpoint_path, check_interval_seconds,
  is_active, sre_email_list, auth_type,
  token_endpoint_url, token_request_body, token_header_path,
  headers_json, request_body_json,
  enable_docker_validation, expected_docker_image,
  created_at, updated_at

Table: monitor_logs
  id, monitor_id (FK), checked_at, status (UP/DOWN/DEGRADED),
  http_status_code, failure_reason, response_time_ms,
  alert_sent (boolean), notes

Table: app_settings
  id, smtp_host, smtp_port, smtp_username, smtp_password,
  smtp_from_address, use_tls

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DATABASE SETUP — H2 EMBEDDED (DEFAULT)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Use H2 in FILE mode so data persists across restarts.
NO server, NO install — H2 runs inside the JVM automatically.

application.yml (default / local profile):

  spring:
    datasource:
      url: jdbc:h2:file:./data/monitordb
      driver-class-name: org.h2.Driver
      username: sa
      password: ""
    h2:
      console:
        enabled: true
        path: /h2-console     ← browser UI for inspecting data
    jpa:
      database-platform: org.hibernate.dialect.H2Dialect
      hibernate:
        ddl-auto: update      ← auto-creates all tables on startup
      show-sql: false

pom.xml dependency:
  <dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
  </dependency>

Data is stored in: ./data/monitordb.mv.db  (auto-created on first run)
H2 console available at: http://localhost:8080/h2-console
  → JDBC URL: jdbc:h2:file:./data/monitordb
  → Username: sa  |  Password: (blank)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
POSTGRESQL SWAP (PRODUCTION / TEAM ENV)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
To switch to PostgreSQL later, just replace application.yml with:

  spring:
    datasource:
      url: jdbc:postgresql://localhost:5432/monitordb
      username: your_user
      password: your_password
      driver-class-name: org.postgresql.Driver
    jpa:
      database-platform: org.hibernate.dialect.PostgreSQLDialect
      hibernate:
        ddl-auto: update

And swap the pom.xml dependency:
  <dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
  </dependency>

No code changes required — only config changes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REACT FRONTEND (Single Page App)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Pages / Components:

1. Dashboard (/)
   - Cards for each monitor showing: name, env badge,
     current status (UP=green / DOWN=red / DEGRADED=amber),
     last checked timestamp, response time
   - Auto-refreshes every 30 seconds
   - Filter by environment (SIT / UAT / OAT / PT)
   - "Run Now" button per card

2. Monitor Form (/monitors/new and /monitors/:id/edit)
   - Fields for all monitor config fields above
   - Dynamic section: shows Docker image fields only when
     monitorType == HEALTH and enableDockerValidation is checked
   - Dynamic section: shows token auth fields only when
     authType == BEARER_TOKEN
   - Headers editor: add/remove key-value row pairs
   - Request body: JSON textarea (shown for POST/PUT)
   - Environment dropdown: SIT, UAT, OAT, PT
   - Check interval input (seconds)
   - SRE email list input (comma-separated, validated)

3. Monitor Detail / Logs (/monitors/:id)
   - Status history chart (last 24h - timeline bar, green/red)
   - Paginated log table: timestamp, status, HTTP code,
     response time, failure reason, alert sent
   - Uptime % calculation displayed

4. Settings (/settings)
   - SMTP configuration form (host, port, user, pass, TLS, from address)
   - Test email button (sends a test email to verify config)
   - Save settings

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IMPLEMENTATION NOTES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Use Spring WebClient (non-blocking) for all HTTP checks
- Use Jackson for JSON parsing; use JsonPath for token extraction
- Implement MonitorSchedulerService that maintains a 
  ConcurrentHashMap<Long, ScheduledFuture<?>> for dynamic scheduling
- EmailService must use HTML templates (Thymeleaf or inline HTML)
- Log every check attempt to monitor_logs regardless of outcome
- Do not re-send alert email if monitor was already DOWN in previous 
  check (avoid alert flooding) — only alert on state transition UP→DOWN
- On recovery (DOWN→UP) send a recovery email to SRE list
- Use environment-specific application.yml profiles for 
  default base URLs per environment if applicable

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DELIVERABLES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Generate the complete implementation including:
1. Spring Boot project structure with all packages
2. All JPA entities, repositories, services, and controllers
3. MonitorSchedulerService with dynamic scheduling logic
4. MonitorCheckService with all check type implementations
5. EmailAlertService with HTML email templates
6. All React components and pages
7. application.yml with all configurable properties
8. Flyway/Liquibase SQL migration scripts for DB schema
9. README with setup, run, and configuration instructions

Start by generating the project structure, then implement 
each layer top-down: entities → repositories → services → 
controllers → frontend components.
