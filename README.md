# Eva2

## Separate input validation from the signup payload

The hero `.form` in [index.html](practice-startkit/index.html) has no explicit action and its input has no `name`. Even after correcting the input type, a conventional form submission cannot serialize that unnamed email field. For a real integration, supply a named field and a verified endpoint and inspect the request using dummy values only; the current mockup does not send an email to a signup service.
