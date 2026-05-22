### 2026-04-17
#### Commit: [b57441dc0aad2b858fb22246ca274988b04899c7](https://github.com/fyrahundra/final-project/commit/b57441dc0aad2b858fb22246ca274988b04899c7)
#### Changed from TipTap to monaco for code, not because TipTap didn't work but because I dont see a point in implementing functions like auto indent when monaco has them.
***

### 2026-04-17
#### Last documentation - commit [0721128eb9b98ae59f16bd8e63846b5576ea5e04](https://github.com/fyrahundra/final-project/commit/0721128eb9b98ae59f16bd8e63846b5576ea5e04)

#### Summary of big changes since last commit:
- Docker: The code runner that was using a sandboxed docker container that was deleted when it finished has been changed to a "normal" container with strict limitations. If I could have had it my way I would have kept the previus implementation, however due to how hosting dockerfiles on render works this is not possible.

- Admin: A admin promotion script and git-workflow has been created to make sure there is an admin in the prod version. There is also a admin dashboard that is split into the active sessions and the "admin requests" (more on this later).

- Render: Since this project is a monorepo I have learnt how to set up a render.ymal for blueprint hosting. Otherwise the hosting has been the same as projects when I have only hosted a server and website.

- Instructor promotion: The instructor promotion is something that students can do from the main authenticated page. This means that an "admin request" is sent to the dashboard and from there the admin can either approve or reject the request. 
