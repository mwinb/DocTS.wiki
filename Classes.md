# Classes

## DocApp

The DocApp class is responsible for binding all routes, methods, and middleware to an express application. It is recommended that any DocApp classes (many can be initialized for version control purposes) be instantiated at entry point of the application. For

### Parameters:

- `DocAppConfig: {}`
  - `path: string` (optional, defaults to root)
  - `showApi: boolean` (optional, default: false)
    - This provides a simple html page @GET/path that lists all routes as links and their respective methods.
  - `middleware: Middleware[]` (optional)
    - Sets the path middleware.
  - `controllers: Controller[]` (required)
    - any class with the Controller Decorator.
    - Throws error with information about the class if a non-controller decorated classes are passed
  - `expressApplication: Express.Application` (required)
  - `router: Express.Router` (required)

### Example:

```typescript
// server.ts
const port = 5000;
const expressApp = express();
const appV1 = new DocApp({
  path: '/v1',
  showApi: true,
  middleware: [pathMiddleware],
  controllers: [new SatelliteController()],
  expressApplication: expressApp,
  router: express.Router()
});

expressApp.listen(port, () => {
  console.log(`App listening on the port ${port}`);
  if (appV1.showApi) console.log(`View v1: http://localhost:${port}${appV1.path}`);
});
```

---

## HttpError

Extends the Error class and is caught with the HttpErrorHandler decorator or by default in Route decorated async functions. HttpErrorHandler can be disabled by setting the applyHttpError parameter in Route to false.

### Parameters:

- `code: number` (required)
- `message: string` (required)

### Example:

```typescript
throw new HttpError(404, 'Not Found');
```