Note: inspired by [this article](https://www.atlassian.com/agile/product-management/requirements)

```
Goals:
* 🤝 shared understanding among teams and other stake holders
* 👉 providing clear direction toward a product's purpose
* 👌 not get caught up with spec'ing out every detail to deliver the right software
```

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

Note: these (or at least the initial set) are adopted from the individual use cases described in the 'LRS Use cases' document.

| # | User story title | User story description | Priority | Notes |
| ------ | ------ | ------ | ------ | ------ |
| 1 | Tool identification for resource(s) from external web app (`LRS-UC1`) | The researcher has access to one or more linguistic resources, via a CLARIN resource discovery application (primarily VLO or VCR) or via a cloud service and wants to process it in some way or another. | HIGH | |
| 2 | Tool identification for resource(s) from local machine (`LRS-UC4`) | The researcher has local access to one or more linguistic resources (hence access was not obtained via any external web application) and wants to process it in some way or another. | HIGH |  |
| 3 | Tool identification for resource(s) held remotely on a generic online location (`LRS-UC5`) | The researcher has online access to one or more linguistic resource(s) (hence access was not obtained via any integrated web application) and wants to process it with the help of the Switchboard. | HIGH |  |
| 4 | `LRS-UC10` | Identify a tool to process a sample resource supplied via direct input | MEDIUM |  |
| 5 | `LRS-UC2` | List all available tasks and respective tools | MEDIUM |  |
| 6 | `LRS-UC3` | Add, remove or modify an application from the Switchboard tool registry | MEDIUM |  |
| 7 | `LRS-UC6` | Demonstrate the Switchboard functionality | MEDIUM |  |
| 8 | `LRS-UC7` | Enable users to provide feedback and report problems | MEDIUM |  |
| 9 | `LRS-UC9` | Test tool availability | LOW |  |
| 10 | `LRS-UC8` | Collect usage information | LOW |  |


## User interaction and design

TODO: mockups/wireframes

## Questions

Things we need to decide or research:

| Question | Outcome |
| ------ | ------ |
| First question... | First outcome... |

## Not doing

The Switchboard is not intended to be a tool to process, deposit or visualize resources in itself. It’s functionality should focus (as much as possible) on its sole purpose: to aid users finding the tools they need for operating the resource(s) they are interested on. Providing a tool discovery service extended by functionality to create a seamless bridge between resource discovery and processing tools.