You cAn use Window.open toh open pdf aur kuch in new tab 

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

# Maan le tujhe info bhejni ajeeb garib tarike se so ye bhi ek tarika 

1 >protected api
```javascript
import { useNavigate } from "react-router-dom";

function ProtectedAPI({ children, perPage }) {

    const navigate = useNavigate();

    const token = localStorage.getItem("token");

    if (!token) {
        navigate("/login");
        return null;
    }

    return children({
        token: token,
        perPage: perPage
    });
}

export default ProtectedAPI;
```
2 App.js
````javascript
<Router>
    <Routes>

        <Route path="/login" element={<Login />} />

        <Route path="/" element={<Signup />} />

        <Route
            path="/dashboard"
            element={
                <ProtectedAPI perPage={10}>
                    {({ token, perPage }) => (
                        <Dashboard
                            token={token}
                            perPage={perPage}
                        />
                    )}
                </ProtectedAPI>
            }
        />

    </Routes>
</Router>
````
now you can acess 
````js
function Dashboard({ token, perPage }) {

    console.log(token);
    console.log(perPage);

    return (
        <div>
            <h1>Dashboard</h1>
            <p>Per Page: {perPage}</p>
        </div>
    );
}

export default Dashboard;
````
### Imp correction 
```js
import { Navigate } from "react-router-dom";
return <Navigate to="/login" replace />;
/// ye niche wale example m jaha apne aap authentication pura hone pe redirect vhaa aise 
import { Navigate } from "react-router-dom";

function ProtectedRoute({ isAuthenticated, children }) {
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
}
///Navigate ki jagh ye use

And baaki jagah useNavigate hi use 
````

### Aur itna jayda route na lena ho toh 
```js
<Route
    path="/dashboard"
    element={
        <ProtectedAPI>
            <Dashboard
                token={localStorage.getItem("token")}
                perPage={10}
            />
        </ProtectedAPI>
    }
/>
```


# Use Context 
Isko aise bhi use 

```js
import { createContext, useContext, useState } from 'react';

// 1. Create the Context
const ThemeContext = createContext(null);

export default function App() {
  const [theme, setTheme] = useState('light');

  const toggleTheme = () => {
    setTheme((prevTheme) => (prevTheme === 'light' ? 'dark' : 'light'));
  };

  // 2. Wrap child components in the Provider and pass the shared value
  // Note: In React 19+, you can use <ThemeContext value={...}> directly
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// Intermediate component (doesn't need to receive or pass down any props)
function Toolbar() {
  return (
    <div>
      <h2>Toolbar</h2>
      <ThemeButton />
    </div>
  );
}

// 3. Consume the Context in any deeply nested child component
function ThemeButton() {
  const { theme, toggleTheme } = useContext(ThemeContext);

  return (
    <button
      onClick={toggleTheme}
      style={{
        background: theme === 'dark' ? '#333' : '#eee',
        color: theme === 'dark' ? '#fff' : '#000',
        padding: '10px 20px',
      }}
    >
      Current Theme: {theme} (Click to toggle)
    </button>
  );
}

```

