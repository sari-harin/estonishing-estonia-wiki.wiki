# Code Review

First of all, the code is well structured. We can clearly make out the frontend and backend parts. When reviewing the source code, it is generally clean and simple, making it easy to understand, and it is logically well-written. Here are some detailed reviews and suggestions.

## About consistency: Design issues

#### Naming patterns - not important
- The code has consistent naming pattern rule (`snake_case`) but the usual rule of JavaScript and TypeScript is `camelCase`. But if you keep this consistent naming rule through the overall source code, then there will be no problem.

## About Source Code Efficiency / Redundancy: Design issues and Inefficient Code

#### Reduce code duplication
- There are few repeated codes in source codes, and you can create utility module that can handle conversion logic for some source code files that has repeated codes.
- For example, in `location.ts` and `part.ts`, the `convertToBackendTimeFormat` function is repeated.
- Similar problem in `GroupForm.svelte` and `PartForm.svelte`.

#### Reduce repeat of similar structure
- Some source codes repeat similar structures, so consider refactoring common elements into shared/reusable components for simple future maintenance and reduce repeat of similar structure.
- For example, source codes in cards repository (`frontend/scr/lib/client/cards`).

## About Anti-Patterns

#### Direct DOM manipulation
- The code uses `window.location.reload()` after the form submission and this can be considered as an anti-pattern in Svelte. Svelte is quite reactive, so forcing a page reload is better to be avoided. To avoid this anti-pattern, the code should manage state reactively and update the DOM.

#### Usage of panic
- Some of the functions rely on `panic` for error handling, which is not ideal. Proper error handling mechanisms are better to replace these panics.

## About Possible Error/Bugs

#### Use of basic validation
- Most schemas use basic validation, such as `z.string()`, `z.number()`, etc. This increases risk of errors that are caused by taking invalid malignity data which are intended to attack the server. Consider adding more detailed and specific validation rules for data, by using such as `.min()`, `.string().email()`, etc.

#### Memory leakage possibility
- Like, in `LocationCard.svelte`, code dynamically creates an URL for an image by using `URL.createObjectURL()` (when an image exists for the location). But the `URL.createObjectURL()` allocates memory for the created object URL each time it is called. With this, if there are changes in `location.image`, new URL objects will be created on each update, but old ones are not cleaned up until the component is destroyed and this leads to memory leakage. To handle this, the code should clean up the old URL each time when a new one is created.

#### Error handling in service calls
- In some of the functions, errors are not sufficiently categorized or handled so it may make troubleshooting difficult.
- For example, in `AddBooking`, `UpdateBooking`, `DeleteBooking` functions.

# Installation test

The application is also easy and logical to build. Indeed, we just need to read the `README.md` files and follow the procedure. For instance, in order to build the application, we need to go to the root directory and start `docker compose up`. The frontend and the Postgres database built well. We were able to run the application in a local environment. However, we had a little issue with the backend at the beginning, it was not deploying correctly. That is the reason why we contacted the team to have some help. They responded fastly and gave us the solution, which was just a problem with an environment variable. We can therefore highlight their responsiveness and effectiveness. Nonetheless, it would have been nice to have some comments in the code, because it is quite hard to understand what the files and the functions do as a reader. As well, the `README.md` files should be more documented, because we faced several difficulties to build the app (for instance, we need to add a huge package “go” if you want to test it, and it is not written in the files). A manual which explains how to use the app would be also welcome.

# Acceptance test

### Automated tests
Taking the code into account, there are integration tests present for the following:
- Making HTTP requests (GET, POST, PUT, DELETE) to various API endpoints, such as for:
  - Components
  - Products
  - Locations
  - Languages
  - Bookings
  - Customer groups
  - Configurations
  - Discounts and prices

These tests are running via the pipeline.

Unit tests and end-to-end tests are not present.

### Requirements testing

#### iter2-release
- Support for creating locations - works
- Support for deleting locations - works
- Support for editing locations - works
- Support for creating products - works
- Support for deleting products - works
- Support for editing products - issue: blank page shows, reload causes internal error (500)
- Initial work on stepper/general flow, but no full implementation - works (first three steps are implemented)

#### iter3-release
- Add support for translations - issue: you can manage languages (see below), but translations on the customer site are not available unless you edit all locations/parts/etc manually
- Add support for setting open times per location - works
- Support for creating parts/components - works
- Support for deleting parts/components - works
- Support for updating parts/components - works
- Add support for creating languages - works
- Add support for deleting languages - works
- Add support for updating languages - works
- Add support for creating configs - issue: No config created without any error message if the value is e.g., 2
- Add support for deleting configs - works
- Add support for updating configs - works
- Initial work on flow, almost implemented - works
- Language selection cookie storage - works
