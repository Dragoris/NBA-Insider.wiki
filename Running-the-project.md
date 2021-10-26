To run the project Navigate to the root directory 

`cd nba-insider/`
&
`./mvnw spring-boot:run`

### Build the project
`./mvnw build`

Find "ghost" servers PID to kill them!

`netstat -ano | findstr :8080`

windows powershell
`taskkill /pid <pid number>`

linux 
`netstat -ano | grep :8080`
`pkill <pid>`
