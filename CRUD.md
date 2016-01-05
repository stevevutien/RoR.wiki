#### Read  
Action: index, show  
`def index  
    @subjects = Subject.sorted  
end`  

#### Create  
Action: new, create

#### Update  
Action: edit, update  

#### Delete  
Action: delete, destroy  

#### Controller  
`rails generate controller Subjects index show new edit delete`  

#### Routes  

