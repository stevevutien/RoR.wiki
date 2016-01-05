### Strong Parameters:
- Security purposes, only take some selected params
- Select certain key value pairs from params hash

>     Eg: curl -d "user[admin]=true"  

>      def create @user = User.new user_params end

>      def user_params

 >       params.require(:user).permit(:name)

>      end

- Params: when call a post action like create

### form_for
- pass a model as an argument

#### validations
>     validates :email, format: { with: EMAIL_PATTERN }, uniqueness: true, presence: true

#### Read  
Action: index, show  


#### Create  
Action: new, create

#### Update  
Action: edit (find user), update (update_attributes)  

#### Delete  
Action: delete, destroy  

#### Controller  
`rails generate controller Subjects index show new edit delete`  

#### Routes  

