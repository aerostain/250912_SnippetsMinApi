# Demo Minimal Api
## Api cats
> url: [cats](https://developers.thecatapi.com/view-account/ylX4blBYT9FaoVd6OhvR?report=bOoHBz-8t)

### GET
1. Crear un cliente http
2. Traer toda la respuesta GetAsync()
3. Comprobar si fue exitosa
4. De la respuesta(resp) separar el Content y de ahí obtener el Result

```csharp
app.MapGet("api/cats", async () =>
{
    string url = "https://api.thecatapi.com/v1/images/search?limit=10";
    using var client = new HttpClient();
    var response = await client.GetAsync(url);
    response.EnsureSuccessStatusCode();
    var listCats = response.Content.ReadAsStringAsync().Result;
    return listCats;
});
```

### Blazor Webassembly