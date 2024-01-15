# Setup

There are two main files that you'll need to create to override the styles. Create these in your application. 

```
app/views/layouts/action_auth/application.html.erb
app/views/action_auth/sessions/new.html.erb
```

## layouts/action_auth/application.html.erb
You can the copy the contents from the [source](https://github.com/kobaltz/action_auth/blob/main/app/views/layouts/action_auth/application.html.erb) and modify it according to the style of your application. Below is the base example. Typically, you'll just want to be adjusting the styles. So, you may not want to bring in the `action_auth/application` stylesheets, but instead use your own.

```
<!DOCTYPE html>
<html>
<head>
  <title>Action Auth</title>
  <%= csrf_meta_tags %>
  <%= csp_meta_tag %>
  <%= stylesheet_link_tag "action_auth/application", media: "all" %>
  <%= javascript_include_tag "action_auth/application", "data-turbo-track": "reload", type: "module" %>
  <% if ActionAuth.configuration.webauthn_enabled? %>
    <%= tag :meta, name: :webauthn_auth_url, content: action_auth.webauthn_credential_authentications_url %>
    <%= tag :meta, name: :webauthn_cred_url, content: action_auth.webauthn_credentials_url %>
    <%= tag :meta, name: :webauthn_redirect_url, content: action_auth.sessions_url %>
  <% end %>
</head>
<body class="bg-light">
  <div class="container bg-white border pb-3">
    <%= yield %>
  </div>
  <div class="action-auth--text-center">
    <%= yield(:cancel_path) %>
  </div>
</body>
</html>
```
Could become something like this... This is using the "parent" application's stylesheet and have added some TailwindCSS classes.
```
<!DOCTYPE html>
<html class="h-full scroll-smooth bg-white antialiased __variable_e66fe9 __variable_eab306">
  <head>
    <title>example</title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    <%= stylesheet_link_tag "application", media: "all" %>
    <%= javascript_include_tag "action_auth/application", "data-turbo-track": "reload", type: "module" %>
    <% if ActionAuth.configuration.webauthn_enabled? %>
      <%= tag :meta, name: :webauthn_auth_url, content: action_auth.webauthn_credential_authentications_url %>
      <%= tag :meta, name: :webauthn_cred_url, content: action_auth.webauthn_credentials_url %>
      <%= tag :meta, name: :webauthn_redirect_url, content: action_auth.sessions_url %>
    <% end %>
  </head>
  <body class="flex h-full flex-col">
    <%= yield %>
    <%= yield(:cancel_path) %>
  </body>
</html>
```
Notice that the main things changed here are adding the CSS classes and using the main applications' CSS instead of the one provided in Action Auth. However, you do NOT want to remove the javascript or metatags from Action Auth's template as these are required for WebAuthn to function properly.

## app/views/action_auth/sessions/new.html.erb

Similar to the layouts page, we can copy the [new.html.erb](https://github.com/kobaltz/action_auth/blob/main/app/views/action_auth/sessions/new.html.erb) into its respective folder structure. The main thing here is that you keep the form the same.

```
<%= form_with(url: sign_in_path) do |form| %>
  <div class="mb-3">
    <%= form.label :email, style: "display: block" %>
    <%= form.email_field :email, value: params[:email_hint], required: true, autofocus: true, autocomplete: "email" %>
  </div>

  <div class="mb-3">
    <%= form.label :password, style: "display: block" %>
    <%= form.password_field :password, required: true, autocomplete: "current-password" %>
  </div>

  <div class="mb-3">
    <%= form.submit "Sign in", class: "btn btn-primary" %>
  </div>
<% end %>

<div class="mb-3">
  <%= link_to "Sign Up", sign_up_path %> |
  <%= link_to "Reset Password", new_identity_password_reset_path %> |
  <%= link_to "Verify Email", identity_email_verification_path %>
</div>
```

You can modify this to have it's own images from your main application and styles as needed. Make sure that any references to the main application are using the `main_app` which is a helper provided by the Rails Engines. So, this could look like this

```
<div class="relative flex min-h-full shrink-0 justify-center md:px-12 lg:px-0">
  <div class="relative z-10 flex flex-1 flex-col bg-white px-4 py-10 shadow-2xl sm:justify-center md:flex-none md:px-28">
    <main class="mx-auto w-full max-w-md sm:px-4 md:w-96 md:max-w-sm md:px-0">
      <div class="flex">
        <%= link_to main_app.root_path do %>
          <%= image_tag "logo.png", class: "h-12 w-auto sm:h-16" %>
        <% end %>
      </div>
      <h2 class="mt-20 text-lg font-semibold text-gray-900">Sign in to your account</h2>
      <p class="mt-2 text-sm text-gray-700">
        Don't have an account?
        <%= link_to "Sign up" , sign_up_path, class: "font-medium text-blue-600 hover:underline" %>
        today.
      </p>
      <p style="color: green"><%= notice %></p>
      <p style="color: red"><%= alert %></p>

      <%= form_with url: sign_in_path, html: { class: "mt-10 grid grid-cols-1 gap-y-8"} do |form| %>
        <div>
          <%= form.label :email, "Email address", class: "mb-3 block text-sm font-medium text-gray-700" %>
          <%= form.email_field :email, value: params[:email_hint], required: true, autofocus: true, autocomplete: "email", class: "block w-full appearance-none rounded-md border border-gray-200 bg-gray-50 px-3 py-2 text-gray-900 placeholder-gray-400 focus:border-blue-500 focus:bg-white focus:outline-none focus:ring-blue-500 sm:text-sm" %>
        </div>

        <div>
          <%= form.label :password, class: "mb-3 block text-sm font-medium text-gray-700" %>
          <%= form.password_field :password, required: true, autocomplete: "current-password", class: "block w-full appearance-none rounded-md border border-gray-200 bg-gray-50 px-3 py-2 text-gray-900 placeholder-gray-400 focus:border-blue-500 focus:bg-white focus:outline-none focus:ring-blue-500 sm:text-sm" %>
        </div>
        <div>
          <%= form.submit "Sign in →".html_safe , class: "group inline-flex items-center justify-center rounded-full py-2 px-4 text-sm font-semibold focus:outline-none focus-visible:outline-2 focus-visible:outline-offset-2 bg-blue-600 text-white hover:text-slate-100 hover:bg-blue-500 active:bg-blue-800 active:text-blue-100 focus-visible:outline-blue-600 w-full" %>
        </div>
        <div class="mt-2 text-sm text-gray-700">
          <%= link_to "Reset Password" , new_identity_password_reset_path, class: "font-medium text-blue-600 hover:underline" %> |
          <%= link_to "Verify Email" , identity_email_verification_path, class: "font-medium text-blue-600 hover:underline" %>
        </div>
      <% end %>
    </main>
  </div>
  <div class="hidden sm:contents lg:relative lg:block lg:flex-1">
    <%= image_tag "placeholder.jpg", class: "absolute inset-0 h-full w-full object-cover" %>
  </div>
</div>
```

## Results

Before

![image](https://github.com/kobaltz/action_auth/assets/635114/45cdb708-762a-4bb3-af9c-5905be60597d)

After

![image](https://github.com/kobaltz/action_auth/assets/635114/8afdc808-ae84-4f2a-882f-0de1bccff122)
