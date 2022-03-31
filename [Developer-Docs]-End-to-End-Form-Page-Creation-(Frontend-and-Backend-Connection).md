# [Developer Docs] End to End Form Page Creation (Frontend and Backend Connection)

**Step 1: Create your UI (Form Page)**

***

**Step 2: In dataFormats.go add/edit your data schema**

<pre>type Example struct {
	Field_1     int
	Field_2     int
	Field_3     int
	Field_3     int
	Field_4     string
}</pre>

Ensure that each field starts with a **capital** letter

***

**Step 3: In StartUp.go inside StartUp Function add Db.Auto**<br>
`Db.AutoMigrate(&Example{})`

***

**Step 4: In main.go add the POST function along with your desired route**

<pre>r.POST("/example", func(c *gin.Context) {
		c.Writer.Header().Set("Access-Control-Allow-Origin", "*")
		c.Writer.Header().Set("Access-Control-Allow-Credentials", "true")
		c.Writer.Header().Set("Access-Control-Allow-Headers", "Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization, accept, origin, Cache-Control, X-Requested-With")
		c.Writer.Header().Set("Access-Control-Allow-Methods", "POST, OPTIONS, GET, PUT")
		reqData, _ := ioutil.ReadAll(c.Request.Body)
		var ex Example
		json.Unmarshal(reqData, &ex)
		insertRow := Example{Field_1: ex.Field_1, Field_2: ex.Field_2, Field_3: ex.Field_3, Field_4: ex.Field_4}
		Db.Create(&insertRow)
	})</pre>

***

**Step 5: In the respective components index.js file add the following code**

<pre>
const Example = () => {

  const[field_1, setField1] = useState();
  const[field_2, setField2] = useState();
  const[field_3, setField3] = useState();
  const[field_4, setField4] = useState();

  const handleSubmit = (e) => {
    e.preventDefault();
    const info = {field_1, field_2, field_3, field_4};

    fetch('http://localhost:8080/example', {
      method:'POST',
      mode: 'no-cors',
      headers: {'Content-Type': 'application/json',
      'cache-control': 'no-cache',
      'Access-Control-Request-Headers':'*',
      'Access-Control-Request-Method':'*' },
      body: JSON.stringify(info)
    }).then(() => {
      console.log(info);
    })
  }

  return ( ... )
}

export default Example
</pre>

***
**Step 6: In the same index file for any CFormInput components add the following attribute to it (do match it with the type in your Go data struct)**
`onChange={(e) => setField1(parseInt(e.target.value))}`
`onChange={(e) => setField4(e.target.value)}`


***

From Steps 1-6 if done correctly insertion into database will happen (do keep on checking with [DB Browser for Sqlite](https://sqlitebrowser.org/))

***

**Step 7: Create your UI (View Page)**

***
**Step 8: In your main.go file add the following GET method function**

<pre>
r.GET("/getExamples", func(c *gin.Context) {
		var examples []Example
		result := Db.Find(&examples)
		c.JSON(200, examples)
	})
</pre>
You can now test this route immediately in your browser it will be available at localhost:8080/getExamples


***
**Step 9: For fetching the data onto your react component page you created in Step 7 write the following section**
<pre>
const exampleView = (props) => {

  const [data, setData] = useState(null);
  
  const getData = () => {

    fetch("http://localhost:8080/getExamples").then(function (response) {
      console.log(response);
      return response.json();
    }).then(function(myJSON){
      console.log(myJSON);
      setData(JSON.stringify(myJSON));
    })
  }
  useEffect(() => {
    getData()
  },[])

  return ( ... )
}

export default exampleView;
</pre>

***

**Step 10: Now to show this data after fetching it**
Create another component in same parent component folder and add the reference for this in imports 
`import ExampleDataShow from './ExampleDataShow';`
<br>
Send the data to this additional component using this logic:
`{data && <ExampleDataShow data ={data}/>}`

# **Finished**