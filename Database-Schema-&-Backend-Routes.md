# Database Schema

![](https://github.com/bilbopicard/feesh/blob/master/assets/schema2.png)

# Backend Routes

## Users

GET /api/users
 * Returns all information for all users

GET /api/users/:id
 * Return the information for one user

POST /api/users/:id/reviews
* Creates a new review for a specific user

## Appointments

GET /api/appointments
 * Returns all appointments

GET /api/appointments/:id
 * Returns the information for one appointment

PUT /api/appointments/:id
 * Edits the information for one appointment

POST /api/appointments
 * Creates a new appointment

DELETE /api/appointments/:id
 * Deletes an appointment

## Reviews

GET /api/reviews
 * Return all reviews

GET /api/reviews/:id
 * Return a specific review

PUT /api/reviews/:id
 * Edit a specific review

DELETE /api/reviews/:id
 * Delete a specific review

GET /api/reviews/users/:id
 * Return reviews of a specific user

