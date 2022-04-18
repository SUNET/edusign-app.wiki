This is the entry point into the work environment for the development of the eduSign dashboard.
The workflows involved in this development, and the way this development is divided up into tasks,
and the way these tasks are specified in this wiki, are described in
[this introduction](/intro).

# 1. Dashboard

This development is structured according to a UX-based approach.
In this approach, the main objects we consider are components;
so the development should be governed by the design of the components that will compose the dashboard.
A component is going to be described by the specification of 2 aspects:

* Visual aspects, given as images and clarifications in words;
* Behavioural aspects, given as user stories.

Components are arranged in a tree: there is a top level component (dashboard) that, 
visually, is composed of a number of areas, each of which if occupied by a child component,
which itself is composed of a number of areas, etc.

There are also components that are common subcomponents of more that one parent,
such as buttons, or modal windows. These are described as special children of the main component.

To achieve these ends, each component will have its own page in this wiki,
and the structure of pages in the wiki will correspond to the structure of the tree of components.
Each component will have a name and a code, also given by the structure of components.
So the top component (dashboard) will have code "1",
a component that is one of the children of this top component might have a code "1.3",
and a grand children of this might have code "1.3.2.1".

Each component (each page of the wiki) will thus have 4 main sections:

1. General description of the component;
2. Visual aspects of the component;
3. User stories provided by the environment;
4. Children of the component.

Entries in sections 2 and 3 will correspond with development tasks.
Thus, each of them will correspond to an issue in the issue tracker.
To associate issues with components, we will use labels;
So, we will have a label "1 - Dashboard", or "1.2.3 - List of personal documents".
We will also use labels to distinguish bugs from features.
It will probably also be good to have some way to check, in the wiki,
what is the development status of each task.

Finally, we will use milestones to group issues into releases,
so that, for example, if there is going to be a version 1.1.2 release,
the tasks that need to be completed for that release will have issues assigned to the v1.1.2 milestone.