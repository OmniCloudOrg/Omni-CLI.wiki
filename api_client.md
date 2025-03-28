# api_client (src)

Path: `src/api_client.rs`

## Table of Contents

* [struct ApiClient](#struct-ApiClient)
* [fn new](#fn-new)
* [fn with_base_url](#fn-with_base_url)
* [fn with_api_key](#fn-with_api_key)
* [fn with_header](#fn-with_header)
* [async fn request](#async-fn-request)
* [async fn get](#async-fn-get)
* [async fn post](#async-fn-post)
* [async fn put](#async-fn-put)
* [async fn delete](#async-fn-delete)
* [async fn patch](#async-fn-patch)

## Public Items

### struct ApiClient

#### Definition

```rust
pub struct ApiClient {
    client: Client,
    base_url: String,
    headers: HeaderMap,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        let mut headers = HeaderMap::new();
        headers.insert("Content-Type", HeaderValue::from_static("application/json"));
        
        let client = Client::builder()
            .timeout(Duration::from_secs(30))
            .build()
            .expect("Failed to build HTTP client");
            
        Self {
            client,
            base_url: String::from("http://localhost:8002/api/v1"),
            headers,
        }
    }
    
    pub fn with_base_url(mut self, base_url: &str) -> Self {
        self.base_url = base_url.to_string();
        self
    }
    
    // ... function definition continues
    // ... function body
}
```

### fn with_base_url

#### Definition

```rust
    pub fn with_base_url(mut self, base_url: &str) -> Self {
        self.base_url = base_url.to_string();
        self
    }
    
    pub fn with_api_key(mut self, api_key: &str) -> Self {
        self.headers.insert(
            "Authorization", 
            HeaderValue::from_str(&format!("Bearer {}", api_key))
                .expect("Invalid API key format")
        );
        self
    }
    
    pub fn with_header(mut self, key: &str, value: &str) -> Self {
        self.headers.insert(
            HeaderName::from_bytes(key.as_bytes()).expect("Invalid header name"), 
            HeaderValue::from_str(value).expect("Invalid header value")
        );
        self
    }
    // ... function definition continues
    // ... function body
}
```

### fn with_api_key

#### Definition

```rust
    pub fn with_api_key(mut self, api_key: &str) -> Self {
        self.headers.insert(
            "Authorization", 
            HeaderValue::from_str(&format!("Bearer {}", api_key))
                .expect("Invalid API key format")
        );
        self
    }
    
    pub fn with_header(mut self, key: &str, value: &str) -> Self {
        self.headers.insert(
            HeaderName::from_bytes(key.as_bytes()).expect("Invalid header name"), 
            HeaderValue::from_str(value).expect("Invalid header value")
        );
        self
    }
    
    pub async fn request<T, U>(&self, method: Method, endpoint: &str, body: Option<&T>) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    // ... function definition continues
    // ... function body
}
```

### fn with_header

#### Definition

```rust
    pub fn with_header(mut self, key: &str, value: &str) -> Self {
        self.headers.insert(
            HeaderName::from_bytes(key.as_bytes()).expect("Invalid header name"), 
            HeaderValue::from_str(value).expect("Invalid header value")
        );
        self
    }
    
    pub async fn request<T, U>(&self, method: Method, endpoint: &str, body: Option<&T>) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        let url = format!("{}{}", self.base_url, endpoint);
        
        let mut request = self.client.request(method, &url);
        request = request.headers(self.headers.clone());
        
        if let Some(data) = body {
            request = request.json(data);
        }
    // ... function definition continues
    // ... function body
}
```

### async fn request

#### Definition

```rust
    pub async fn request<T, U>(&self, method: Method, endpoint: &str, body: Option<&T>) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        let url = format!("{}{}", self.base_url, endpoint);
        
        let mut request = self.client.request(method, &url);
        request = request.headers(self.headers.clone());
        
        if let Some(data) = body {
            request = request.json(data);
        }
        
        let response = request.send().await?;
        
        match response.status() {
            StatusCode::OK | StatusCode::CREATED | StatusCode::ACCEPTED => {
                let data = response.json::<U>().await?;
                Ok(data)
            },
    // ... function definition continues
    // ... function body
}
```

### async fn get

#### Definition

```rust
    pub async fn get<U>(&self, endpoint: &str) -> Result<U> 
    where 
        U: DeserializeOwned,
    {
        self.request::<(), U>(Method::GET, endpoint, None).await
    }
    
    pub async fn post<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::POST, endpoint, Some(body)).await
    }
    
    pub async fn put<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::PUT, endpoint, Some(body)).await
    // ... function definition continues
    // ... function body
}
```

### async fn post

#### Definition

```rust
    pub async fn post<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::POST, endpoint, Some(body)).await
    }
    
    pub async fn put<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::PUT, endpoint, Some(body)).await
    }
    
    pub async fn delete<U>(&self, endpoint: &str) -> Result<U> 
    where 
        U: DeserializeOwned,
    {
        self.request::<(), U>(Method::DELETE, endpoint, None).await
    // ... function definition continues
    // ... function body
}
```

### async fn put

#### Definition

```rust
    pub async fn put<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::PUT, endpoint, Some(body)).await
    }
    
    pub async fn delete<U>(&self, endpoint: &str) -> Result<U> 
    where 
        U: DeserializeOwned,
    {
        self.request::<(), U>(Method::DELETE, endpoint, None).await
    }
    
    pub async fn patch<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::PATCH, endpoint, Some(body)).await
    // ... function definition continues
    // ... function body
}
```

### async fn delete

#### Definition

```rust
    pub async fn delete<U>(&self, endpoint: &str) -> Result<U> 
    where 
        U: DeserializeOwned,
    {
        self.request::<(), U>(Method::DELETE, endpoint, None).await
    }
    
    pub async fn patch<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::PATCH, endpoint, Some(body)).await
    }
    // ... function body
}
```

### async fn patch

#### Definition

```rust
    pub async fn patch<T, U>(&self, endpoint: &str, body: &T) -> Result<U> 
    where 
        T: Serialize + ?Sized,
        U: DeserializeOwned,
    {
        self.request::<T, U>(Method::PATCH, endpoint, Some(body)).await
    }
    // ... function body
}
```

