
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
