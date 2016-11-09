The API should be RESTful, using JSON for payload encoding. 
The server-side implementation of the API should use Express.js

### Endpoints

**Genres**

* `GET /api/genres` list all available genres <br />
* `GET /api/genres/:_id` list only one genre from database by id param <br />
* `POST /api/genres` add genre by name <br />
* `PUT /api/genres/:_id` update genre with particular id   <br />
* `DELETE /api/genres/:_id` delete genre  <br />

**Movies**

* `GET /api/movies` list all available movies 
* `GET /api/movies/:_id` list only one movie from database by id param
* `POST /api/movies` add movies with all key values
* `PUT /api/movies/:_id` update movie with particular id  
* `DELETE /api/movies/:_i` delete movie 

