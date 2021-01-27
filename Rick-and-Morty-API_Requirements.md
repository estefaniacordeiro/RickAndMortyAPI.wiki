1. WEB STRUCTURE (PILL)

  3 main sections:
  * HEADER: 
     - Project title
  * SIDEBAR: 
     - List of episodes of the first API pagination.
     - Button to load the next page of episodes below the previous one (with scroll).
   * MAIN CONTAINER
      - Details of the elements.

2. STEPS TO DEVELOPMENT

* Step 1: 
  - Create the web structure.
  - In the sidebar to show an episode list (page 1), allowing the user the option to show more episodes (page 2 and 3) through a button located after the last item in the list using the pagination of the API. 
      NOTE: You have to take into account that the user will be able to scroll in this list if it exceeds the height of the screen.

* Step 2: 
  - When the user clicks on an item in the episode list, you should display the information of the episode in question in the main container .
  - Information to show:
      * Name
      * Air date (optional)
      * Episode code (ex: "S01E01")
      * Character [ ]
* Step 3: 
   - Once the main information of the episode is shown in the main container , you should also show the following information for each of the characters that appear in that
episode:
       * Character name
       * Character status
       * Character specie
       * Character image

3. REQUIREMENTS

● You must create a Postman collection with all the requests that you need for this project.
● You must use Axios to make several request in parallel.
● All the code, including comments, needs to be written in English.
● Delete unused files.
● You can use only one HTML file.
● Organize CSS files in a clear and orderly manner.
● You must use Git, Github and features branches.
● You must follow the Git commit best practices in the following guidelines:
     https://chris.beams.io/posts/git-commit/
● Every input elements and buttons (except checkboxes that should have a size of 20x20px with padding or margin around them) should have a minimum height or height of 44px such that users can interact with them on mobile
devices.
● You must use semantic HTML5 elements for all the contents of application.

EXTRA REQUIREMENTS: 
As an extra requirement, you must adapt your website so that whether it is  accessed from mobile or desktop, the elements on the screen are displayed correctly.

4. EXTRAS

 * Step 1: 
   -  If the user clicks on a character , you should show this information about the character in the main container:
       * Character gender
       * Character origin name (ex: Earth (C-137))

 * Step 2: 
   - Once the previous step of the characters has been implemented, you must show a
button that will load the detailed information of the origin location in the main
container :
       * Location name
       * Location type
       * Location dimension
       * Residents list: 
          NOTE: If you select an item from this list, return to information character!!!

 * Step 3: 
    - Show in the character view the list of episodes in which this character appears:
       * Episode name
       * Episode code
         NOTE: If you click on an episode in the list, the information of that episode will be shown in the main container as you have previously implemented.

5. TESTING

Website compatible with:
- Safari
- Firefox
- Chrome

6. RESOURCES

● AXIOS: 
https://github.com/axios/axios
● AXIOS CDN: 
https://unpkg.com/axios/dist/axios.min.js
● AJAX: 
https://www.w3schools.com/xml/ajax_intro.asp
