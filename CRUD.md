![Figure 1](https://www.dropbox.com/s/4s7oerlq6id0857/Screenshot%202015-10-24%2002.49.53.png?dl=0)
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

