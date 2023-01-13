# Getting Started with the Game Dev SIG

## ***Quick Setup***
Welcome to the Speed ACM Game Dev SIG, Here is a quick setup guide for the tools we'll be using this semester:

1. **Godot Game Engine**

Download the Godot game engine (Mono Version) with C# support:

- https://godotengine.org/download

Since we're getting the mono version we'll also need the .NET SDK which you can download here:

- https://dotnet.microsoft.com/en-us/download

2. **GitHub**

We'll be using the GitHub desktop for our integration with Godot, so you'll need to download that as well:

- https://desktop.github.com/

Once you've downloaded and installed GitHub Desktop follow [This Guide](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop) For how to clone the game dev repository onto your computer 


**FAQ**

[What is GitHub Desktop?](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/overview/getting-started-with-github-desktop)

[What is Git?](https://www.simplilearn.com/tutorials/git-tutorial/git-vs-github)

## Loading project into Godot

Make sure you've already cloned the repository to GitHub desktop, if you haven't, follow the guide above.

1. Open Godot
You should land on the project manager. From there, hit the "Import" button. 

![image](https://user-images.githubusercontent.com/69913344/212354452-430d640a-6d46-45cb-a538-c847945c92b3.png)

Click the "Browse" button and find where the repository is stored. (This is most likely in your documents under GitHub)

Once you've found it, open the project.godot file

![image](https://user-images.githubusercontent.com/69913344/212354708-5837fb37-0657-4161-ad3a-4e9c95842d6e.png)

Done! This is the project you'll open every time no matter which branch you're on because it will update alongside your GitHub desktop client.

## Working on Your first issue / Enhancement

### 1. from our [GitHub repository](https://github.com/speedacm/GameDevSHMUP), navigate to the Projects Tab 

![image](https://user-images.githubusercontent.com/69913344/212355079-33ee22fd-a0ba-405b-bacd-2c74c3dfe09a.png)


### 2. Pick your first issue

On the left side is the ToDo list with a list of issues to work on. Pick an unassigned issue or create a new one by using the 'Add Item' button at the bottom. 

![image](https://user-images.githubusercontent.com/69913344/212355120-04547ef5-657a-4047-b883-123763dda80c.png)


Click on the issue, if it's a draft, hit the "convert to issue button". From there, select the GameDevSHMUP repository.

![image](https://user-images.githubusercontent.com/69913344/212355193-a786d6c0-9b22-46f6-8c52-c4bedb95ffd9.png)


Assign yourself to the issue,  provide a short description and add relevant labels. 

![image](https://user-images.githubusercontent.com/69913344/212355253-ce3de8d3-f465-4965-8da3-01130131c020.png)

Click the "Open in a new tab Button".

### 3. Start Working!

From the new tab, under the "Development" subheading, click "Create a branch"

![image](https://user-images.githubusercontent.com/69913344/212368706-379fee87-1f00-4d9f-8d8f-30d3495caa2b.png)

select the "Open branch with GitHub Desktop" option, then hit create branch.

![image](https://user-images.githubusercontent.com/69913344/212368933-66cb8da7-3d11-4aca-8289-479e81865d28.png)

This should automatically open your GitHub Desktop app with the branch for your issue loaded on. 

Once, you open Godot you'll be on the branch for your issue, so make the changes you need within the engine.

Once you're finished making changes, provide a description for your changes and commit them to the branch

![image](https://user-images.githubusercontent.com/69913344/212369006-593646d2-895c-40c4-a1e8-8c65e02b67d2.png)

Then, hit the "Push Origin" Button" to send it back to our cloud repository.

![image](https://user-images.githubusercontent.com/69913344/212369077-99eacd8d-3765-47bd-96d5-80ac55db4f78.png)

### 4. Create a Pull request

Navigate back to our [GitHub Site](https://github.com/speedacm/GameDevSHMUP)

If you pushed recently, GitHub should recognize this and a yellow box will pop up with a "Compare & Pull Request" button in it. Click on this to move directly to your branch. 

If that is no longer there, Click the "Branches" button and select the branch you were working on.

![image](https://user-images.githubusercontent.com/69913344/212369291-5f5f9410-5dee-43cf-81a3-fda37bb8ab16.png)

Provide a description of the changes you made and/or the changes you'd like for us to review, then add me (Devin Ward) or Elijah Spicer as a reviewer.

![image](https://user-images.githubusercontent.com/69913344/212369452-d3ac1d8d-2f12-4c8a-aadb-0df6fb839ca8.png)


All done! We'll look over the features and discuss merging, if everything works we'll merge it into the master file and it becomes part of the game!



