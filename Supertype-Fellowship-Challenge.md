> This Wiki page contains instructions specific to members of Supertype Fellowship. 

### [Supertype Fellowship's](https://fellowship.supertype.ai) Front End Development Challenge

Please refer to the home page [of this wiki](https://github.com/supertypeai/collective/wiki) for creating and submitting your profile onto Collective. 

All of the instructions apply, with a small addition. In `/data/profiles/<your-name>.json`, your reviewer might add the following key-value pair:
```    
{
    // your unique fellowship id and verification status
    "supertype_fellowship_id": 44,
    "supertype_proof_of_verification": false
}
```

Below are some guidance specific to the Supertype Fellowship and it's Proof of Contribution process. 

1. Supertype Collective is open to anyone in the Fellowship program (both for our free members and those with a Plus subscription). If you are a Fellowship Plus member, and are relatively new to working with Git and GitHub in a team settings, consider taking advantage of the **Guided Onboarding** one-on-one session to get acquainted with the process. This will be a 45-min video call between you and one of the qualified mentors at Supertype Fellowship, to demonstrate how you can "take your code out of development and into production", and answer any questions you might have.

2. To successfully complete this Challenge, you will need to have considerable familiarity with React and front end (HTML, CSS, JS), and some knowledge of Next.js. Read the other pages on this Wiki for more detailed instructions on how to create your own Developer Profile on Supertype Collective

3. You should use the Pull Request feature to submit your changes
![image](https://user-images.githubusercontent.com/16984453/221395667-acc10c5b-9a80-47b2-a719-0999d9f004a5.png)

    - This allows the maintainer / reviewer to review your code before merging it into the `main` branch where it gets picked up by production
    - This also allow you to obtain a PR number that you can submit as Proof of Contribution on the Fellowship platform to accumulate the points and badges on your account

4. Supertype's Proof of Contribution is API driven and fully automatic. When you submit a PR number pointing to a merged contribution, Supertype Fellowship will instantly make an API call to the Challenge's repository to verify that the submitted pull request is merged