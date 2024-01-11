# Welcome to the minitest-openapi wiki!

## Developer Experience
Right now this Repo is in a state of flux and we are exploring ideas to get the developer experience right.
Minitest has two styles Spec Mode and Unit Tests.

### Spec Mode
This mode is more familiar to Rspec users and offers easier possibilities for nesting tests. 
This is the model rswag follows.

### Unit Test Mode
Rails by default generates integration tests in unit test format. Our gem should blend in as invisible as possible into the normal Rails workflow. Therefore Unit Test Mode should be an excellent choice to enhance API tests with OpenAPI specifics.
Rspec-Openapi https://github.com/exoego/rspec-openapi came up with this approach:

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