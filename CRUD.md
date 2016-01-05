
#### Create  
Action: new, create

#### Read  
Action: index, show  
`def index  
    @subjects = Subject.sorted  
end`  


#### Update  
Action: edit, update  

#### Delete  
Action: delete, destroy  

#### Controller  
`rails generate controller Subjects index show new edit delete`  

#### Routes  

