# Welcome to the minitest-openapi wiki!

## Developer Experience
Right now this Repo is in a state of flux and we are exploring ideas to get the developer experience right.
Minitest has two styles Spec Mode and Unit Tests.

### Spec Mode
This mode is more familiar to Rspec users and offers easier possibilities for nesting tests. 
This is the model rswag follows.

### Unit Test Mode
Rails by default generates integration tests in unit test format. Our gem should blend in as invisible as possible into the normal Rails workflow. Therefore Unit Test Mode could be an good choice to enhance API tests with OpenAPI specifics. But there are a few things that need to be solved.

Rspec-Openapi https://github.com/exoego/rspec-openapi for example came up with this approach:

	class TablesTest < ActionDispatch::IntegrationTest
	  openapi!
	
	  test "GET /index returns a list of tables" do
	    get '/tables', params: { page: '1', per: '10' }, headers: { authorization: 'k0kubun' }
	    assert_response :success
	  end
	
	  test "GET /index does not return tables if unauthorized" do
	    get '/tables'
	    assert_response :unauthorized
	  end
	
	  # ...
	end

Although this approach seems simple and straight forward it leaves open a few questions:

**How do we want to handle the annotation part like descriptions, examples etc. in this flat structure?**

Following this example the GET /tables request will need tags and an overall description. How do we want to define this once and not repeat ourselves again and again for slight variations of the test with a different response code. 
Probably some nesting is needed which would lead us to the territory of Spec Style.
Are there other ways? This is something that is not solved in the respec-openapi gem.

Our gem should blend in as invisible as possible into standard rails integration tests. Here is an example. Note that several verbs are tested in one file by default:

	require "test_helper"
	
	class PetsControllerTest < ActionDispatch::IntegrationTest
	 setup do
	  @pet = pets(:one)
	 end
	
	 test "should get index" do
	  get pets_url, as: :json
	  assert_response :success
	 end
	
	 test "should create pet" do
	  assert_difference("Pet.count") do
	   post pets_url, params: { pet: { name: @pet.name } }, as: :json
	  end
	
	  assert_response :created
	 end
	
	 test "should not create pet with empty name" do
	  assert_no_difference("Pet.count") do
	   post pets_url, params: { pet: { name: "" } }, as: :json
	  end
	
	  assert_response :unprocessable_entity # or the specific error code your API returns
	  assert_includes @response.body, "error" # check if the response body contains 'error'
	 end
	 ...
	end


## DSL Ideas

### Blocks

# Welcome to the minitest-openapi wiki!

## Developer Experience
Right now this Repo is in a state of flux and we are exploring ideas to get the developer experience right.
Minitest has two styles Spec Mode and Unit Tests.

### Spec Mode
This mode is more familiar to Rspec users and offers easier possibilities for nesting tests. 
This is the model rswag follows.

### Unit Test Mode
Rails by default generates integration tests in unit test format. Our gem should blend in as invisible as possible into the normal Rails workflow. Therefore Unit Test Mode could be an good choice to enhance API tests with OpenAPI specifics. But there are a few things that need to be solved.

Rspec-Openapi https://github.com/exoego/rspec-openapi for example came up with this approach:

	class TablesTest < ActionDispatch::IntegrationTest
	  openapi!
	
	  test "GET /index returns a list of tables" do
	    get '/tables', params: { page: '1', per: '10' }, headers: { authorization: 'k0kubun' }
	    assert_response :success
	  end
	
	  test "GET /index does not return tables if unauthorized" do
	    get '/tables'
	    assert_response :unauthorized
	  end
	
	  # ...
	end

Although this approach seems simple and straight forward it leaves open a few questions:

**How do we want to handle the annotation part like descriptions, examples etc. in this flat structure?**

Following this example the GET /tables request will need tags and an overall description. How do we want to define this once and not repeat ourselves again and again for slight variations of the test with a different response code. 
Probably some nesting is needed which would lead us to the territory of Spec Style.
Are there other ways? This is something that is not solved in the respec-openapi gem.

Our gem should blend in as invisible as possible into standard rails integration tests. Here is an example. Note that several verbs are tested in one file by default:

	require "test_helper"
	
	class PetsControllerTest < ActionDispatch::IntegrationTest
	 setup do
	  @pet = pets(:one)
	 end
	
	 test "should get index" do
	  get pets_url, as: :json
	  assert_response :success
	 end
	
	 test "should create pet" do
	  assert_difference("Pet.count") do
	   post pets_url, params: { pet: { name: @pet.name } }, as: :json
	  end
	
	  assert_response :created
	 end
	
	 test "should not create pet with empty name" do
	  assert_no_difference("Pet.count") do
	   post pets_url, params: { pet: { name: "" } }, as: :json
	  end
	
	  assert_response :unprocessable_entity # or the specific error code your API returns
	  assert_includes @response.body, "error" # check if the response body contains 'error'
	 end
	 ...
	end


## DSL Ideas

### Blocks
One approach could be to create a document_api method that receives a block. In this block we could offer methods to define properties of the specific endpoint. This could look like this:

	class UsersControllerTest < ActionController::TestCase
	  test "should get user" do
	    document_api do
	      summary "Get a user"
	      description "Fetches a user by ID."
	      # ... other OpenAPI specific fields
	    end
	
	    get user_url(users(:one))
	    assert_response :success
	    # ... rest of the test
	  end
	end
	
Another question would be how we would group blocks now.
One approach could be to nest blocks?

	class UsersControllerTest < ActionController::TestCase
	  document_api do
	    summary "Get a user"
	    description "Fetches a user by ID."
	    # ... other OpenAPI specific fields
	
	    test "should get user" do
	      document_api do
	        # specialized Open API fields
	      end
	
	      get user_url(users(:one))
	      assert_response :success
	      # ... rest of the test
	    end
	
	    test "should return 404 when not finding user" do
	      document_api do
	        # specialized Open API fields
	      end
	
	      get user_url(99999)
	      assert_response :not_found
	      # ... rest of the test
	    end
	  end
	end