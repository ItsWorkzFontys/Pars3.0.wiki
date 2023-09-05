Code Style

The Code Style contains general guidelines about programming within the organization. These rules should be known by heart over time. They're not subject to frequent change, because they indicate principles instead of detailed instructions. For the same reason, the rules are formulated in a more abstract way than the definitions of done.

* All written code adheres to the rules specified in configuration-based code style files in the codebase (e.g. .editorconfig, .eslintrc.json).

* It is allowed to deviate from the code style and definitions of done, given that argumentation is documented.

* New files within an existing directory follow a similar naming pattern.

* The contents of new files follow a similar structure as existing files within that directory.

* Don't [reinvent the wheel](https://en.wikipedia.org/wiki/Reinventing_the_wheel) .

* Before implementing a new solution: check if a similar situation has already occurred previously in the codebase. Reuse code as much as possible,   and don't install new packages if the problem can be solved with currently installed packages. If you're not sure, ask a colleague with more coding experience at SLT.

* The entire codebase is written in en-US.

* All written code is properly documented, unless it's obvious what it is and does in one glance.

* The more complex the code, the more documentation is expected. Especially whenever an explicit decision was made over another possible solution, document why this solution was chose over the other.

* There are no magic variables.

* By default, magic variables are not allowed. Only when extracting a value into a dedicated variable makes it unclear, it is allowed. An example of this could be a Quantity = "5"

* Keep it [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) .

* If it is not possible to keep the code DRY (due to other priorities at that moment or it's outside of the scope of the pull request) it is allowed create a technical debt item in the sprint board and reference it in the pull request

* Namespaces for new files follow the existing structure in that project. For example, the Model project has the same folder structure as the Service project.

* Follow the conventions of each programming language as much as possible.

*    For example, follow the HTML Id naming conventions: use some-html-id instead of someHtmlId. Use Pascal casing for C# methods and properties. Follow [markdown syntax](https://daringfireball.net/projects/markdown/syntax) .

* Performance is considered application-wide.

* Keep filenames as simple as possible, without adding contextual information which can be inferred from their location.

* For example, don't write open-ap/open-ap-overview.cshtml, but write open-ap/overview.cshtml. 

Models

Models are normalized by the [3NF standard](https://en.wikipedia.org/wiki/Third_normal_form) . No bool or Enum types are used to indicate the state of entities where one or more of these states entail new data or constraints. Normalization is a fairly standard concept and we assume that you are familiar with this concept and how you apply it. The only thing we need to talk about this rule here is the exceptions. It is allowed to use an Enum or bool within a class, provided that no exclusive data belongs to different states. For example, a class Foo may have a bool field named IsApproved to indicate that it is approved (or not). However, this is not allowed if in the same example there is a need to add a comment to false, to save a date of approval or true, etc. In that case, multiple entities must be added. Incidentally, the need to associate exclusively with a specific state is also 'new data' and so in that case it must also be split up.

Repositories

* Apply batching to write operations (update, insert, delete), and read operations which involve large amounts of data.
* Entity Framework is used by default for database access. 

Logging (back-end)
* https://www.dataset.com/blog/the-10-commandments-of-logging/

Standard
Backend
* https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions

Frontend
