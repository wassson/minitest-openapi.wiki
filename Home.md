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

