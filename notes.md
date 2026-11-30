# Workshop Notes

## Coderabbit.yml File
There were a few issues with this file
- When copy/pasting from the PDF, the file had all of its indentation removed, which I rebuild manually. 
- The actual content of the yml file itself had multiple syntax issues, stemming from the "reviews" property being accidentally left on the Comment line, which caused some cascading syntax errors for all immediate properties below it (auto_review, enabled, etc).
	- both `auto_review` and `path_instructions` must be immediate children properties of `reviews`. 
	- To fix this, the `reviews` and `auto_review` properties need to be on their own lines, with `auto_review` nested below `reviews` along with `path_instructions`, then the remaining properites such as `enabled` and `drafts` get nested within `auto_review`.
- There are mixed yml styles being used, for example within `path_instructions` we have properties that leverage both a hyphen prefix, and no prefix at all. Let's omit the hyphen since it's not used elsewhere. 
  