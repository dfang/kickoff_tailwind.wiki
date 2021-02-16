Login As other user (better in admin)

https://github.com/heartcombo/devise

https://github.com/oivoodoo/devise_masquerade

https://gorails.com/episodes/devise-masquerade

https://github.com/ankane/pretender


## snippets: 

add to shared/_link.html.erb for return back in kickoff_tailwind template, 

```
<% if user_masquerade? %>
  <div class="bg-indigo-500">
    <div class="container px-2 py-4 mx-auto font-sans font-medium text-center text-white">You're logged in as <%= current_user.name %>.
        <%= link_to back_masquerade_path(current_user) do %>Logout <% end %>
    </div>
  </div>
<% end %>
```

rails g administrate:views user

add to admin/users/show.html.erb

```
<%= link_to "Login As", masquerade_path(page.resource), class: "button" %>
```
