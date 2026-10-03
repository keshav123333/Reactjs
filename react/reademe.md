
this is from \ route
```react
                       <button
                            onClick={() =>
                                window.location.href =
                                `/book/${book.id}`
                            }
                        >
                            Read Book
                        </button>

```
```react
function App() {

    return (

        <BrowserRouter>

            <Routes>

                <Route
                    path="/"
                    element={<Home />}
                />

                <Route
                    path="/book/:id"
                    element={<BookReader />}
                />

            </Routes>

        </BrowserRouter>

    );
}
```
bookreaer hai ye 
```react

import { useParams } from "react-router-dom";


function BookReader() {

    const { id } = useParams();
```

# React Link use 
```react
<Link to="/" className="back-button">
  ← Back
</Link>
```

```react
<Route
  path="/book/:id"
  element={<BookDetails />}
/>
```
ye hume yha bhej dega  link se bhej sakta hai aise 

# useparams 

```react
function BookDetails() {

  const { id } = useParams();

````
aise id behj sakta and aise tu usse use kar sakta 
````react
 <Route
          path="/book/:id"
          element={<BookDetails />}
        />
````
