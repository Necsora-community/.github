# Use case: Marco and the gym management application

Marco is not a programmer. He owns several gyms and wants software to manage them. He wants a high-quality software product, built with artificial intelligence tools, and he wants to avoid "AI slop".

## The problem

"AI slop" is low-quality software produced by AI in bulk, without care: it looks finished and may even run, but it is full of duplicated code, hidden mistakes, weak security and parts that nobody checked. It is cheap to generate and expensive to trust, and it is hardest to spot for someone who is not a developer.

Today, when someone asks an AI to build an application, it usually starts from a blank page. Every time it rewrites the same basic parts, such as user accounts, login and emails, and every time they come out a little different. The result is slow to produce, hard to trust and hard to maintain, and a person who is not a developer has no way to tell whether it is any good.

Reusing existing modules would help, but modules written by different people rarely fit together: nobody has described in a common way what each one offers, what it needs and how it connects to the others.

Necsora solves this. Modules follow shared conventions, the catalog makes them easy to find, and the deployer puts them together. The AI builds only what is genuinely new, and the person who asked for the application can rely on the rest.

## Goal

A working gym application, assembled from existing modules plus one new module, built by the LLM, that holds what is specific to gyms.

## Who does what

| Who | Role |
| --- | --- |
| Marco | Has the idea, answers the LLM's questions and approves |
| Marco's LLM (the AI assistant he already uses) | Looks in the catalog, writes the missing module, assembles the application and checks that it works |
| Catalog ([`necsora-catalog`](https://github.com/Necsora-community/necsora-catalog)) | The shop window of ready-made modules, each with a clear description of what it offers and needs |
| Deployer ([`necsora-deployer`](https://github.com/Necsora-community/necsora-deployer)) | Starts the assembled application on Marco's computer |

## The story

1. **Marco signs up to the Necsora catalog.** The catalog offers ready-to-use software modules. It gives him access to an MCP server, which he connects to his own LLM. From then on, his LLM can search the catalog and use what it finds.
2. **Marco tells his LLM what he wants.** "I want to manage several gyms, with members, courses and bookings, and an email when someone books."
3. **The LLM explores the catalog through its MCP server** and sorts what Marco needs into three groups: modules that can be used as they are, including some that are already deployed and running; modules that are useful but must be modified; and modules that are missing. For each module the catalog states its price (free, a flat fee, or a charge per use, with any free allowance and monthly cap), so Marco can weigh the cost before choosing. The LLM tells Marco the result, for example that users and login already exist, while a module for emails is missing.
4. **The LLM builds what is missing and adapts what needs changes**, starting with the module that knows about gyms, courses and bookings. It follows the Necsora [conventions](https://github.com/Necsora-community/necsora-conventions), so the new and modified modules fit with the others, and it checks its own work against the rules.
5. **The LLM assembles the application.** The catalog proposes a compatible set of modules. For each one Marco chooses, with the LLM's help, between running his own copy and using one that is already deployed, weighing the cost shown in its description. The LLM records the choice in a single file that describes the whole application.
6. **The application starts on Marco's computer.** The deployer reads the description and launches all the modules together, with the services they need.
7. **Marco tries it.** Someone signs up, a member is created, a booking is made and the confirmation email goes out, all visible locally.
8. **Marco asks for changes.** "Add a waiting list when a course is full." The LLM updates the new module, checks it again and restarts the application, and Marco tries the result. This repeats until he is happy with it.
9. **Marco puts the application online.** When he is happy, he tells the LLM where it should run: a server or a cloud provider he already uses. The deployer turns the same application description into what that place needs, with real passwords, protected access and the right number of copies of each module. Modules Marco chose to use as already deployed are simply connected, not started again, and the LLM shows him the expected monthly cost before he approves. Marco gives his approval and the application goes live for the gyms and their members. Today the deployer covers the local computer and starts every module itself; deploying to a server or cloud, and connecting to modules that are already deployed, are the next steps Necsora is working towards.
10. **Marco decides what comes next.** He can keep improving the application with the LLM, and the module the LLM wrote can be published in the catalog, so the next person who needs gym management starts from it instead of from a blank page.

## Before you start

- The modules' images must be public, or Marco must sign in to the registry that hosts them.
- Modules built by the LLM on the spot need no publishing: they start from their own folder.

*Technical details for the curious: the application description is an `application.yaml`, the modules are described by a `component.yaml`, and the deployer produces a `docker-compose.yaml`. See the [catalog](https://github.com/Necsora-community/necsora-catalog), the [conventions](https://github.com/Necsora-community/necsora-conventions) and the [deployer](https://github.com/Necsora-community/necsora-deployer).*
