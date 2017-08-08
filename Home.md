Explained Cross site scripting attack using a hackers app that submits the applications form with hidden fields behind a button click. User will fall into trap by displaying some attention catching content or offers.

The attach can be stopped if application sends a anti-CSRF token on form load and re validates the token on form submission.

Asp.Net offers similar mechanism by html helper-  @Html.AntiForgeryToken() but the idea is same.