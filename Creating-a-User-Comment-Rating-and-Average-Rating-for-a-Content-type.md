## Step One: Setting Up the Content Type (node-type)
 1. Go to the admin/config/content/fivestar
 1. Create a new Tag called "Rating" (e.g. vote, Rating).
 1. Go to your content type.
 1. Add a new Fivestar Field, called "Rating".
 1. Select Widget type: Stars (rated while viewing).
 1. Save Field.
 1. Select Tag: Rating.
 1. Save field Settings
 1. Select 'Number of stars' (Make sure it will be the same on both the content type and the comments
 1. Be sure to check "Allow users to vote on their own content" otherwise you won't be able to test it working on your own content
 1. Make any other customizations
 1. Save Settings
 1. Go to your content type's display settings.
 1. Click the "Configure" button for the "Rating" field.
 1. Make sure Value to display as stars is set to 'Average Vote' and uncheck "Allow voting on the entity."
 1. Make any other customizations.
 1. Click 'update'
 1. Save your content type

## Step Two: Setting Up the Comments/Ratings

 1. Go to the comment field settings for the content type we just added our field to.
 1. Use 'Add existing field' and add the same 'Rating' field you used on the content type.
 1. Widget: "Stars (rated while editing)".
 1. Save Field.
 1. Select 'Number of stars' (Make sure it is the same as the content type you created above.).
 1. Select Voting Tag: Rating.
 1. Voting target: Parent Node.
 1. Make any other customizations.
 1. Save settings.
 1. Go to the comment display settings.
 1. Click the "Configure" button for the "Rating" field.
 1. Change Value to display as stars: User's Vote.
 1. Change Text to display under the stars: User's vote
 1. Make any other customizations.
 1. Click update.
 1. Click save.
 1. Voila! 