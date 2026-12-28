```{=html}
<div class="list pub-list">
<% for (const item of items) { %>
<div class="pub-item" <%= metadataAttrs(item) %>>
```

<%= item.authors %> (<span class="listing-year"><%= item.year %></span>). <span class="listing-title"><%= item.title %></span>.<% if (item.venue) { %> <%= item.venue %><% } %><% if (item.doi) { %> <https://doi.org/<%= item.doi %>><% } %>

```{=html}
</div>
<% } %>
</div>
```
