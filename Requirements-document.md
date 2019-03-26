Note: inspired by [this article](https://www.atlassian.com/agile/product-management/requirements)

```
Goals:
* 🤝 shared understanding among teams and other stake holders
* 👉 providing clear direction toward a product's purpose
* 👌 not get caught up with spec'ing out every detail to deliver the right software
```

This is a **living document** and all of it parts should be considered work-in-progress. It does not necessarily represent the described application at any past, current or future stage of implementation.

# Language Resource Switchboard Requirements

* Target release: v2.0 ??
* Milestone: ... (TODO)
* Document status: `DRAFT`
* Document owner: [@twagoo](https://github.com/twagoo)
* Developers: [@claus-zinn](https://github.com/claus-zinn), [@andmor-](https://github.com/@andmor-)

### Team goals and business objectives

The CLARIN Language Resource Switchboard (LRS) aims at bridging the gap between resources and tools that can process these resources in one way or another.  The Switchboard can also be seen as an actionable Virtual Tool Registry. For a given resource, it should identify all tools that can process the resource based on the resource’s nature (format) and content (language). Users can then select and invoke the tool of their choosing. By invoking a tool, all relevant information about the resource in question is passed on to the tool, and the tool opens pre-initialised with the information gathered by the Switchboard. This makes it easy for users not only to identify the right tools to operate their resource, but also to initialize the chosen tool in a straightforward way.

The Switchboard should support resources that users find in the VLO, manage in the VCR, store in their cloud space, or hold locally on their machine.

### Background and strategic fit

TODO(?)

Part of EOSC-hub activities.

Plays a key role in CLARIN-Europeana 'vision'

### Assumptions

Tech:
- All actions are performed online, unless specified otherwise
- The resource(s) to be processed can be unequivocally identified e.g. through unique URL(s).

Business:
...

User:

- The user has access to the calling application (where the resource(s) was found, if applicable).
- The user has access in the calling application (where the resource(s) was found, if applicable) to one or more resources to process with the help of the Switchboard.

## Requirements

Note: these (or at least the initial set) are adopted from the individual use cases described in the [Language Resource Switchboard Use Cases document (CE-2018-1196)](https://office.clarin.eu/v/CE-2018-1196-language_resource_switchboard_use_cases.pdf). Where applicable, titles refer to individual use cases from this document by their use case number (`LRS-UC*`).

| # | User story title | User story description | Priority | Notes |
| ------ | ------ | ------ | ------ | ------ |
| 1 | Tool identification for resource(s) from external web app (`LRS-UC1`) | The researcher has access to one or more linguistic resources, via a CLARIN resource discovery application (primarily VLO or VCR) or via a cloud service and wants to process it in some way or another. | HIGH | |
| 2 | Tool identification for resource(s) from local machine (`LRS-UC4`) | The researcher has local access to one or more linguistic resources (hence access was not obtained via any external web application) and wants to process it in some way or another. | HIGH |  |
| 3 | Tool identification for resource(s) held remotely on a generic online location (`LRS-UC5`) | The researcher has online access to one or more linguistic resource(s) (hence access was not obtained via any integrated web application) and wants to process it with the help of the Switchboard. | HIGH |  |
| 4 | Tool identification for sample resource supplied via direct input (`LRS-UC10`) | The researcher (or a presenter demonstrating the Switchboard functionality) would like to quickly identify a processing tool by directly inputting some sample resource into the Switchboard, e.g. typing text into a text input box or speaking to a microphone after activating an audio capture option. | MEDIUM |  |
| 5 | List all available tasks and respective tools (`LRS-UC2`) | The researcher wants to explore all possible processing tasks offered by the CLARIN tool space. Here, the Switchboard is used as a single point of access to explore all available tasks that can be executed over each possible resource type, as well as the tools that support those tasks. The Switchboard presents the researcher with a list of tasks further subdivided in lists of tools for each task. | MEDIUM |  |
| 6 | Switchboard tool registry CRUD management (`LRS-UC3`) | The Switchboard operators want to add, remove or modify the metadata of a tool entry in the tool registry, so that the toolspace offered by the Switchboard to researchers is updated. | MEDIUM | Does not concern end-users |
| 7 | Demonstrate Switchboard functionality (`LRS-UC6`) | A user (‘presenter’) wants to demonstrate the functionality of the Switchboard to interested parties. | MEDIUM | Does concern end-users |
| 8 | Enable users to provide feedback and report problems (`LRS-UC7`) | The Switchboard operators and developers want to collect problem reports regarding the current production version to tackle operational issues and to generate user satisfaction metrics. | MEDIUM |  |
| 9 | Test tool availability (`LRS-UC9`) | The Switchboard operators and developers want to collect basic status information and statistics about all the tools connected to the Switchboard, their availability, and their performance on standard parameters such as response times (ping) | LOW | Does concern end-users |
| 10 | Collect usage information (`LRS-UC8`) | The Switchboard operators and developers want to collect anonymous usage information to tackle operational issues and to improve service quality.  They will want to, for instance, track how often a user changes the detected mediatype to infer meaningful information about the quality of the mediatype detection system. | LOW | Information collection works behind the scenes without active user involvement (and is hence complimentary to requirements `#1`, `#2`, `#3`, `#4` and `#5`). Does not concern end-users. |


## User interaction and design

### Main page
LRS 'organic traffic' landing page providing options of providing input for the tools

[[https://github.com/clarin-eric/LRSwitchboard-doc/raw/master/images/LRS_wireframe_1_main_page_v2.png]]
([source](https://docs.google.com/drawings/d/1eT_3RxE7ol_GW-CqUGiyKSNl23K_kqXQwLEOzQZ8Vig/edit?usp=sharing))

Notes:
* Introduction and tools sections are hidden/collapsed initially but can be expanded at any stage; tools will always show the filtered list of tools - i.e. the complete list if no file or content is provided
* 'Find tools' button is disbaled until either a file is uploaded or a URL or text is entered into the box
* 'Tool inventory' top menu item loads the page in a state with no resource input and the tools section expanded (no filtering, default options, group by task)

#### Open questions/undecided aspects
* ...

### Tools selection
After an input file has been provided (externally or via the main page) the list of tools is expanded if not already shown. The input section (drop area/text input) are replaced with the input characteristics form (language and media type).

[[https://github.com/clarin-eric/LRSwitchboard-doc/raw/master/images/LRS_wireframe_2_tools_list_v3_initial.png]]
([source](https://docs.google.com/drawings/d/1tOXxK1Rsk-4ismXQpfSWWgK8IJ1ZHebTqkl0KELPLrU/edit?usp=sharing))

As shown above, initially the options for the tools list are not expanded. Next to the table of tools, a 'scrollspy' component lists all available tasks giving a quick overview and means of navigating to the tools within a specific task category.

[[https://github.com/clarin-eric/LRSwitchboard-doc/raw/master/images/LRS_wireframe_2_tools_list_v3.png]]
([source](https://docs.google.com/drawings/d/1nsZ0ohRMmRya7VcIytHqpj4oZxpQLU1IxuP5b9socpU/edit?usp=sharing))

In the state shown above, the 'input' section is collapsed. Within the tool section, the options panel is expanded. The tools table was scrolled down to the 'Text enhancement' section which can also be seen highlighted in the scrollspy. One of the tools was expanded so that its details and the 'Start the tool' button are shown.

#### Open questions/undecided aspects
* Scrollspy to quickly navigate to task categories?
* Advanced options in a collapsed panel?

#### TODOs

### Responsive design/mobile layout

#### Main page

[[https://github.com/clarin-eric/LRSwitchboard-doc/raw/master/images/LRS_wireframe_1_main_page_v2_mobile.png]]
([source](https://docs.google.com/drawings/d/1tqH_spVO6rVIsT51rp6hankFLm9o3Gi4aZEDbe0IGmE/edit?usp=sharing))

#### Tool selection

[[https://github.com/clarin-eric/LRSwitchboard-doc/raw/master/images/LRS_wireframe_2_tools_list_mobile_v3.png]]
([source](https://docs.google.com/drawings/d/1OrceO0tuq4HHgeGPL4eyKZ6SV5OQ_132Ftwu3pIRG64/edit?usp=sharing))

## Questions

Things we need to decide or research:

| Question | Outcome |
| ------ | ------ |
| What should the LRS's (deafult) behaviour be with respect to resource identified by a PID? Note: also depends on CLARIN's expectation/requirements regarding PID support by tools | To be discussed/decided |
|How to deal with tools that require authentication? Should we distinguish between federated auth and other (custom) auth options? | To be discussed/decided |

## Not doing

The Switchboard is not intended to be a tool to process, deposit or visualize resources in itself. It’s functionality should focus (as much as possible) on its sole purpose: to aid users finding the tools they need for operating the resource(s) they are interested on. Providing a tool discovery service extended by functionality to create a seamless bridge between resource discovery and processing tools.