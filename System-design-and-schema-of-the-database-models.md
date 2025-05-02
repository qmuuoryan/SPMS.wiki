* User ~  Handles user authentication and role management (Student, Supervisor, Lecturer)
* Student ~ Handles registration number and project submissions
* Supervisor ~ Handles supervision of student projects
* project to be done ~ Contains title, description, status (pending/approved), and links to student + supervisor
* Proposal ~ File submission linked to project with supervisor feedback
* Announcements ~ Group announcements from lecturers/supervisors to students



creating serializers for all models for converting python objects to JSON or XML format for API responses and ApI requests(deserialization)

created Api viewsets for performing CRUD operations automatically