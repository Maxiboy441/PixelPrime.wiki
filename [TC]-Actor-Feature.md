Following feature is supposed to provide information about the actors of a movie.

- Made by: Maximilian Huber
- Reviewed by: Felipe
- Approved by: Felipe

### DB
Actor Table

| Field         | Data Type     | Example Value                                           |
|---------------|---------------|---------------------------------------------------------|
| name          | VARCHAR       | Will Smith                                              |
| net_worth     | BIGINT        | 350000000                                               |
| gender        | VARCHAR       | male                                                    |
| nationality   | VARCHAR       | US                                                      |
| occupation    | JSON/ARRAY    | ["actor", "film_producer", "record_producer", "television_producer", "rapper", "screenwriter"] |
| height        | DECIMAL       | 1.88                                                    |
| birthday      | DATE          | 1968-09-25                                              |
| is_alive      | BOOLEAN       | true                                                    |
| image_link    | VARCHAR       | https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/TechCrunch_Disrupt_2019_%2848834434641%29_%28cropped%29.jpg/640px-TechCrunch_Disrupt_2019_%2848834434641%29_%28cropped%29.jpg                                                    |



### APIS
- [Ninja Celeb (10K monthly limit)](https://api-ninjas.com/api/celebrity)
- [Wikipedia REST(no limit)](https://en.wikipedia.org/api/rest_v1/#/Page%20content/getContent-media-list)
[!] Add Page URL to the Wikipedia api request header 

### Logic
Service:
1. **Check if actor is in the database (by name)**
    - **If found:**
        - Return actor
    - **If not found:**
        1. **Get Information of Actor by name from Ninja**
            - If multiple results, check for `occupation = actor`
        2. **Get media link from Wikipedia REST by name**
        3. **Get Image via media link**
        4. **Save as new actor in the database**

On click of a actor in the movie page:
1. Direct to a actors page
2. Display Data for a actor

### Questions:
- 