- Images should not exceed their parent: `max-width: 100%`.
- Images should have some padding (margin?) to keep text away when floated.  
- Column helper styles are used in the current Library site and should remain available for the new site as well.
  - `.callout` utilities should remain available.
  - Callouts should handle images (`<figure>` from news articles)
- Social icons from WCMS should be incorporated into Drupal theme
  - Icons from the bottom of the page
  - Icons for sharing news articles

## Development environment

- CSS files need to be in the releases (gulp-zip).
- Releases need to be available on the web and Drupal must be able to see them.
- Vagrant-based development environment seems like the best route.

