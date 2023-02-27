## Developer Profile 
If you've been invited to create a Developer Profile, please follow the instructions below.

### Creating a Developer Profile
1. Create a new branch with the name `profile-<your-name>` where `<your-name>` is your name in lowercase, with hyphens instead of spaces. For example, `profile-dwightsch`. This should correspond to the name of the file you will create in the `pages/p` directory and will be the slug for your profile page. Anyone will be able to see your profile page at `https://collective.supertype.ai/p/<your-name>`.
    - `<your-name>` must be unique. If your name is already taken, you can use your GitHub username instead. It should be 5 characters or more, and should not contain any special characters.
    - Please note that the branch name should start with `profile-` and not `feature-` or `bugfix-` or any other prefix
    - Use your real name. Do not use an offensive or inappropriate name. If you are not comfortable using your real name, you can use your GitHub username

2. Create a new file in the `pages/p` directory with the name `<your-name>.js`. This is where you will write the code for your profile page. You can copy the contents of `pages/p/_template.js` (empty template) into your new file and start editing. You can also copy the contents of any other profile page in the `pages/p` directory and edit it to your liking.
    - All the profile pages are written in React and use the [Tailwind CSS](https://tailwindcss.com/) framework. You can use any of the existing profile pages as a reference.
    - You should ever only need to edit the profile component in your `<your-name>.js`. The `Layout` component is used to wrap the `Profile` component with the header and footer. You can use any of the existing profile pages as a reference.

3. The data for your profile page is stored in the `data/profiles` directory. Create a new file in this directory with the name `<your-name>.json`. This is where you will write the data for your profile page. You can copy the contents of `data/profiles/_template.json` (empty template) into your new file and start editing. You can use any of the existing profile data files as a reference.

4. Once you are done with your profile page, commit your changes and push them to GitHub. Then, create a pull request ("PR") to merge your branch into the `main` branch. Once your pull request is merged, your profile page will be live on the Collective website and accessible at `https://collective.supertype.ai/p/<your-name>`.

If you are a member of Supertype Fellowship, you may be doing this as part of the Front End Development Challenge. If so, please follow [the instructions on the Wiki page](https://github.com/supertypeai/collective/wiki/Supertype-Fellowship-Development-Challenge) related to this section **after your PR has been merged**.
