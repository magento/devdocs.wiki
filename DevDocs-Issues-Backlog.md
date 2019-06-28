The [DevDocs Backlog](https://github.com/magento/devdocs/projects/15) is a project for grooming and tracking issues. Project automation adds `progress` labels.

The dashboard provides issue support for:
* Maintainers and Contributors who are looking for Issues ready and available for development/PR
* Magento Documentation and Maintainers to groom new issues

[[/images/backlog.png]]

## Dashboard Columns and Issue Logic

The [DevDocs Backlog](https://github.com/magento/devdocs/projects/15) has several columns. Each column has specific automation logic based on Issue conditions such as labels, assignee, etc. As issues are entered and worked, a non-human user(or bot) moves Issue Cards on the board through the columns.
Each column has specific logic to determine where issues go.

Review the following to best understand how to work on Issues.

### Ready for Grooming

All new, submitted Issues will be automatically added to this column. Magento Documentation and Maintainers review and update these tickets to make them ready for development.

### Ready for Development

Magento Documentation and Maintainers move tickets from Ready for Grooming to this column. All issues receive the label `Progress: ready for development`. 

All issues in this column are available and free to claim and work. Review the issues and feel free to assignee it to you, and start working on it. When claimed, the issue moves to the Dev in Progress column.

### Good First Issue

This column contains Issues that are great for beginners new to Magento or contributing. All issues are open, unclaimed, and have `good first issue` label. If you have any questions, join us in [#beginners](https://magentocommeng.slack.com/messages/CH8BGFX9D) and [#devdocs](https://magentocommeng.slack.com/messages/CAN932A3H) Slack channels (or [self join](http://tinyurl.com/engcom-slack)).

Review the issues and feel free to assignee it to you, and start working on it. When claimed, the issue moves to the Dev in Progress column.

### Dev in Progress

When an issue is claimed or assigned, the issue moves to this column. This means the Issue is being worked actively. These issues have a `Progress: dev in progress` label.

### Pull Request in Progress

This column contains Issues that have related Pull Requests in an Open state.
If you include Issue link(s) in the Pull Request description, the issue automatically assignees the PR author to this issue and moves it to this column. These issues have a `Progress: PR created` label.

### Done

This column tracks all closed issues. All labels added through automation are removed.

## Additional information

Issues may include a number of labels to track their review and progress, as well as release lines, and more.

For more information on labels used, you may want to review:

* [GitHub Issues Processing Workflow](https://github.com/magento/magento2/wiki/GitHub-Issues-Processing-Workflow)
* [Labels applied by the Magento team](https://devdocs.magento.com/guides/v2.3/contributor-guide/contributing.html#labels)
