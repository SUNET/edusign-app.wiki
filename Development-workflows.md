We are going to follow a UX based approach for the development of the web dashboard for eduSign.
In this approach, the main objects we will consider are *components*,
each of which is going to be specified by the description of 2 kinds of aspects:

* Visual aspects, given as both images and descriptions in words;
* Behavioural aspects, given as user stories.

So, we will use this wiki to design the different components that will compose the dashboard,
and these designs will govern the development process, with this wiki as the source of truth.
An important side of this approach is that the design of these components should be provided
in non-technical terms. Developers implementing these designs should keep track of technical
details somewhere else.

Components are arranged in a tree: there is a top level component (the dashboard) that, 
visually, is composed of a number of areas, each of which is occupied by a child component,
which itself is composed of a number of areas, etc.

Each component will have its own page in this wiki,
and the structure of pages in the wiki will correspond to the structure of the tree of components.
Each component will have a name and a code, also given by the structure of components.
So the top component (dashboard) will have code "1",
child components of the dashboard will have codes "1.1", "1.2", "1.3",
and children of these will have codes "1.1.1", "1.2.3", etc.

In addition, there are components that are common subcomponents of more that one parent component,
such as buttons, or modal windows. These are described as special (reusable) children of the top level component.

Each component (each page of the wiki) will have 4 main sections:

1. General description of the component;
2. Visual aspects of the component;
3. User stories involving the component;
4. Children of the component.

The description in the first section will include the responsibilities of each of the subcomponents,
and how they are integrated into the responsibility of the actual component.

Entries in sections 2 and 3 will correspond with development tasks.
Thus, each of them will correspond to one or more issues in the issue tracker.
To associate issues with components, we will use labels;
So, we will have a label "1 - Dashboard", or "1.2.3 - List of personal documents".
We will also use labels to distinguish bugs from features.
It will probably also be good to have some way to check, in the wiki,
what is the development status of each task.

The ban of technical details from the wiki should also extend to the issue tracker;
all participants in the design should be able to follow the development process
represented in the issues.

Finally, we will use milestones to group issues into releases,
so that, for example, if there is going to be a version 1.1.2 release,
the tasks that need to be completed for that release will have issues assigned to the v1.1.2 milestone.