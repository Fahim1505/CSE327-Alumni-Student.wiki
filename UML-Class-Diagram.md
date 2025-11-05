```mermaid
classDiagram
User <|-- Student
User <|-- Alumni
class User{
- id : Integer 
- name : String 
- email : String
- password : String
+ role : String
# getUserId() Integer
+ getUserName()  String
+ getUserEmail() String 
+ setUserId(id: Integer)  void 
+ setUserName(name: String)  void
+ setUserEmail(email: String)  void 
+ setUserPassword() 
}
class Student{
}
class Alumni{
- graduationYear: integer
+ getGraduationYear()  Integer
+ setGraduationYear(graduationYear: Integer) void

}
User*--Profile
class Profile{
- phone : String
- address 
- currentWork 
- socialLinks 
- imagePath
+ getPhone()  String
+ getAddress()  String
+ getCurrentWork()  String
+ getSocialLinks()  String 
}
Alumni-->Announcement

```