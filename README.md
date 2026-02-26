# JWT Electronics Backend (GitHub-ready)
 
## DB setup (Postgres)
psql -U postgres -c "CREATE DATABASE jwtapp;"
 
## Run
./mvnw clean package
./mvnw spring-boot:run
 
Swagger UI: http://localhost:8080/swagger-ui/index.html
 
Seeded admin: username=admin password=admin123 (change in prod)
MD
 
echo "Project scaffolding created in ./$ROOT_DIR"
echo ""
echo "Next steps:"
echo "1) Open the folder in STS or VS Code."
echo "2) Enable annotation processing (MapStruct + Lombok)."
echo "3) Create DB: psql -U postgres -c \"CREATE DATABASE jwtapp;\""
echo "4) Build with: mvn clean package"
echo "5) Run with: mvn spring-boot:run"
echo ""
echo "To initialize git and push to GitHub:"
echo "  git init"
echo "  git add ."
echo "  git commit -m \"initial commit - jwt_project\""
echo "  git branch -M main"
echo "  git remote add origin https://github.com/<your-username>/jwt_project.git"
echo "  git push -u origin main"