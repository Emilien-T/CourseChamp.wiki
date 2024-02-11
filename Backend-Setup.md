## PostgreSQL database
Updates to domain model (made unidirectional associations for many to one, remove compositions and use OnDeleteAction.CASCADE annotation instead):
![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/6a6f21e4-0baf-4d58-b381-6e8b35b3e10d)


List of PostgreSQL tables generated from Hibernate Annotations:

![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/d6f99ddd-3896-4cc5-b726-001c0d9c45b1)

## ORM
Created many to many relationships using the following strategy (first picture is in the course offering class and the second is in professor): </br>
![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/24ba17d2-8c57-40ab-9578-781952adaca5)

![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/ff061800-4873-434c-ac4f-58586351762c)

To capture the domain model's compositions, we used the OnDeleteAction.CASCADE instead:

![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/bd5c633b-1e86-4a8a-b734-ff198f7d4387)

