# Week 5: Explain it

## 1. Refreshing the browser on `/events/2`

In development the Vite dev server (`npm run dev`) answered that request. There is no file called `/events/2`, so Vite sends back `index.html` for any page path, then Vue Router reads the URL in the browser and shows `EventDetailPage`. After deployment, the production server (for example Nginx) must do the same: send `index.html` for every path that is not a real file. Otherwise a refresh on `/events/2` gives the server's own 404 page instead of the app.

## 2. Can a student still create an event?

Yes. The guard only runs in the browser, so it only controls which page Vue shows. A student can switch the role to Organiser in the header, or skip the app completely and send `POST /events` to the API with curl or the DevTools console. What must stop them is the server: it has to check who is logged in and their role on every request, and refuse the request if they are not an organiser (real login comes in week 8).

## 3. Why a `watch` on the id with `immediate: true`, not `onMounted`

When only the `:id` changes, for example going from `/events/2` to `/events/3`, Vue Router reuses the same `EventDetailPage` component instead of creating a new one. `onMounted` runs only once, when the component is first created, so the page would keep showing event 2 even though the URL says 3. The `watch` runs again every time `eventId` changes, and `immediate: true` makes it also run once at the start, so it covers the first load too.

## 4. Why `storeToRefs(store)` instead of `const { events } = store`

The store is a reactive object, and destructuring it copies the current values into plain variables. Those copies are not linked to the store any more, so when `fetchAll` changes `status` from "loading" to "success", the page would not update and would stay on "Loading...". `storeToRefs` turns each piece of state into a ref that stays connected to the store, so the page updates when the store changes.

## 5. If the POST succeeds and the PATCH fails

The booking is saved, but the event's `booked` count is not increased, so the data no longer agrees: the event shows more free seats than it really has, and more people could book than the capacity allows. The server can avoid this by doing both steps itself in one request: one endpoint that creates the booking and updates the seat count inside one database transaction. If any part fails, the transaction is rolled back and nothing is saved.
