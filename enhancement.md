# Progressive Enhancement

## What is Progressive Enhancement?

'**Progressive Enhancement** is a design philosophy that provides a baseline of essential content and functionality to as many users as possible, while delivering the best possible experience only to users of the most modern browsers that can run all the required code' - [mozilla.org](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement).

In my own words, **Progressive Enhancement** is creating a better user experience (enhancing) for users with the soft- or hardware to run the additional code (thus the progressive part).

In my application I used Progressive enhancement to create a better experience with following and unfollowing. I did this by writing additional code that created a pop-up whenever the user clicked the 'unfollow' button, the pup-up asked if the user really wanted to unfollow the profile. If the user answers yes the profile gets unfollowed, if the user presses the cancel button the action gets aborted. When a user doesnt have functioning javascript, the whole application still works, following and unfollowing included. The only difference is that those users won't be able to get the pup-ups when clicking the unfollow button.

## Following and Unfollowing

Users can follow and unfollow other users, to enhance this experience I created a confirm button. This pops up in a `<dialog>` when the user clicks the unfollow button, when the user clicks follow nothing happens.

When the dialog pops up the user has two options, 'cancel' or 'confirm'. 'Cancel' stops the action of unfollowing and makes the dialog disappear. 'Confirm' proceeds the action of unfollowing and makes the dialog disappear.

```js
// Get all the unfollow buttons
const unfollowButtons = document.querySelectorAll('form button');

// Loop through each button and add an event listener to display the dialog
unfollowButtons.forEach(button => {
 button.addEventListener('click', event => {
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
  const confirmBtn = dialog.querySelector('#confirmBtn');
  confirmBtn.addEventListener('click', event => {
   event.preventDefault();
   form.setAttribute('action', `/following/followlist/${profileId}`);
   form.submit();
  });

  // Handle click event for cancel button
  const cancelBtn = dialog.querySelector('#cancelBtn');
  cancelBtn.addEventListener('click', event => {
   event.preventDefault();
   dialog.close();
  });
 });
});

```
