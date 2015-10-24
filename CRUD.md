![Figure 1](https://photos-5.dropbox.com/t/2/AAAnjZeSTzgsO_YST84SiFbR_67HN4QKJQERnNsqqhccPw/12/11497597/png/32x32/1/1445673600/0/2/Screenshot%202015-10-24%2002.49.53.png/CP3gvQUgASACIAMgBSAHKAEoAg/ldi0e3CjX7x6fUREimeOhkrI7TGANvqm2RtJVc7mbI8?size=1280x960&size_mode=2)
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

