# Client-side Component

My client-side JavaScript/Progressive Enhancement gives the user a better experience when following or unfollowing other user profiles. Without my Progressive Enhancement the user could accidentally unfollow other users without noticing. With my Progressive Enhancement the user gets a pop-up, only when unfollowing so not when following, that asks if the user really wants to unfollow the user in question. This way the user can't accidentally unfollow other users. In my application this wouldn't be a big problem, since I only hard-coded three other users. But in a real life scenario where the user might follow a couple hundred other users, accidentally unfollowing people can definitely go unnoticed.

## Javascript

### Explore page - Progressive Enhancement

Here can view the code I used to progressively enhance the 'explore page' following experience.

```js
// Get all the unfollow buttons
const followButtons = document.querySelectorAll("form button");

// Loop through each button and add an event listener to display the dialog
followButtons.forEach(button => {
  button.addEventListener("click", event => {
    event.preventDefault();
    // Get the form element containing the button that was clicked
    const form = event.currentTarget.parentNode;
    const profileId = form.dataset.profileId;
    const dialog = document.createElement('dialog');
    dialog.setAttribute('data-id', profileId);
    dialog.innerHTML = `
      <form method="dialog">
        <label>Are you sure you want to unfollow?</label>
        <button type="button" id="cancelBtn" value="cancel">Cancel</button>
        <button type="submit" id="confirmBtn" value="default">Confirm</button>
      </form>
    `;
    document.body.appendChild(dialog);
  
    if (button.textContent == 'Unfollow') {
      dialog.showModal();
    } else {
      form.setAttribute("action", `/following/follow/${profileId}`);
      form.submit();
    }
    

    // Handle click event for confirm button
    const confirmBtn = dialog.querySelector("#confirmBtn");
    confirmBtn.addEventListener("click", event => {
      event.preventDefault();
      form.setAttribute("action", `/following/follow/${profileId}`);
      form.submit();
    });

    // Handle click event for cancel button
    const cancelBtn = dialog.querySelector("#cancelBtn");
    cancelBtn.addEventListener("click", event => {
      event.preventDefault();
      dialog.close();
    });
  });
});
```

### Following page - Progressive Enhancement

Here can view the code I used to progressively enhance the 'following page' following experience. As you might've noticed, the code is slightly different for the following page. This is because on the explore page the user can view all other profiles, whether he's following them or not. On the following page the user can only view profiles he's following, as the name of the page suggests. Because of this the code for both pages is slightly different.

```js
// Get all the unfollow buttons
const unfollowButtons = document.querySelectorAll("form button");

// Loop through each button and add an event listener to display the dialog
unfollowButtons.forEach(button => {
  button.addEventListener("click", event => {
    event.preventDefault();
    // Get the form element containing the button that was clicked
    const form = event.currentTarget.parentNode;
    const profileId = form.dataset.profileId;
    const dialog = document.createElement('dialog');
    dialog.setAttribute('data-id', profileId);
    dialog.innerHTML = `
      <form method="dialog">
        <label>Are you sure you want to unfollow?</label>
        <button type="button" id="cancelBtn" value="cancel">Cancel</button>
        <button type="submit" id="confirmBtn" value="default">Confirm</button>
      </form>
    `;
    document.body.appendChild(dialog);
    dialog.showModal();

    // Handle click event for confirm button
    const confirmBtn = dialog.querySelector("#confirmBtn");
    confirmBtn.addEventListener("click", event => {
      event.preventDefault();
      form.setAttribute("action", `/following/${profileId}`);
      form.submit();
    });

    // Handle click event for cancel button
    const cancelBtn = dialog.querySelector("#cancelBtn");
    cancelBtn.addEventListener("click", event => {
      event.preventDefault();
      dialog.close();
    });
  });
});
```

### API

I ended up using the [Quotable API](https://github.com/lukePeavey/quotable), this API gives developers access to random quotes by a wide range of different influentual characters througout history.

Originally I wanted users to be able to insert a quote they relate to in their profiles. When I continue working on this project after this semester I might include registering new users, then I'll give this option when registering. For now I decided to use an API that gives each user a unique quote, as a placeholder.

#### Client-side API use

I decided to use the API client-side for the 'my profile' page. I simply used the `<p  class="myProfile-quote">` I already had to put the random quote in. The fetching of a random quote was quite simple.

This is the code within my `quoteScript.js` file.

```js
const getQuote = async () => {
  try {
    const response = await fetch('https://api.quotable.io/random');
    const quote = await response.json();
    const quoteText = `${quote.content} - ${quote.author}`;
    document.querySelector('.myProfile-quote').innerHTML = quoteText;
  } catch (err) {
    console.log(err);
  }
};

getQuote();
```

#### Server-side API use

I decided to use the API server-side for the 'explore' page. I fetch three quotes server-side and give them to my EJS with the `res.render`. I then loop through the quotes in my ejs using the `forEach` thats already there.

This is the code for my `/explore` route within my `server.js` file.

```js
APP.get('/explore', async (req, res) => {
 const DATA =  await DB.find({}).toArray();

 let quotes = []
 
 try {
        const response = await fetch("https://api.quotable.io/quotes/random?limit=3&maxLength=50");
     quotes = await response.json();
        console.log(quotes);
        res.render('pages/explore', { profiles: DATA, quotes: quotes });
    } catch (err) {
        console.log(err);
        res.render('pages/explore', { profiles: DATA });
    }
});
```

This is the `main` within my `explore.ejs` file.
```html
 <main class='explore-main'>
    <h1>Explore</h1>
    <p>Find new people to follow!</p>
    <div id='profiles'>
      <% let i = 0; %>
      <% if (typeof quotes !== 'undefined') { %>
        <% console.log(quotes); %>
      <% } %>
      <% profiles.forEach((profile) => { %>
        <div class="<%= profile.subId %>">
          <h2><%= profile.name %></h2>
          <p>Age: <%= profile.age %></p>
          <p><%= profile.songs %></p>
          <p id="quoteAndAuthor">
            <% if (typeof quotes !== 'undefined') { %>
              <%= quotes[i].content %> - <%= quotes[i].author %>
            <% } %>
          </p>
          <form action="/follow/<%= profile.subId %>" data-profile-id= "<%= profile.subId %>" method="POST">
            <input type="hidden" name="followStatus" value="<%= profile.follow ? 'false' : 'true' %>">
            
            <% if (profile.follow) { %>
              <button>Unfollow</button>
            <% } else { %>
              <button>Follow</button>
            <% } %>
          </form>
          <img src='<%= profile.image %>'>
        </div>
        <% i++; %>
      <% }); %>
    </div>
  </main>
```
