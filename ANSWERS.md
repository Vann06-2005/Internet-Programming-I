# Week 6 answers

## 1. Is DELETE still idempotent if the second call returns 404?

Yes. Idempotent means that sending the same request once or many times leaves the server in the same state. After the first `DELETE /events/2` the event is gone, and the second call does not change anything: the event is still gone. The status code is different (204, then 404), but idempotency is about the state of the data, not about the response.

## 2. Who blocks the response when CORS is not configured, and why can curl read it?

The browser blocks it. The Vue app on `localhost:5173` and the API on `localhost:3000` have different origins, so the browser only gives the response to the page if the API answers with an `Access-Control-Allow-Origin` header that allows that origin. The server still sends the response; curl is not a browser and does not apply the same-origin policy, so it shows the response anyway.

## 3. Who creates EventsService, when, and how many are created?

Nest's dependency injection container creates it. When the app starts, Nest reads the module (`providers: [EventsService]`), creates one instance, and passes it to every constructor that asks for it, such as `EventsController` and `BookingsService`. By default a provider is a singleton, so there is only one EventsService and everyone shares the same list of events.

## 4. A client sends `"booked": 50`. Which line refuses it, and what would happen without it?

The global `ValidationPipe` in `src/setup.ts` refuses it, with `forbidNonWhitelisted: true`: `booked` is not in `CreateEventDto`, so the request gets a 400 "property booked should not exist". Without that option, `whitelist: true` would silently remove `booked` and the event would be created with `booked: 0`. Without both options, the extra field would reach the service, and a client could set its own booked count.

## 5. Why is the "not enough seats" rule in BookingsService?

The service holds the data and the business rules, so the rule is checked in one place, whatever calls it: the controller, another service or a test. The controller only maps HTTP to service calls. The Vue form check is only for the user's comfort: anyone can send a request with curl and skip the form, so the server must check the rule itself. Doing it in one request on the server also avoids the week 5 problem where two requests could leave the data half updated.
