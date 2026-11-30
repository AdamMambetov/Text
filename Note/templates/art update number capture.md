<%*
dv = app.plugins.plugins.dataview.api

const files = dv.pages('"Art/content"')
	.sort(f => f.created, "asc")

let file = dv.page(`Art/content/${tp.file.title}.md`)
let title = file.file.name
let num = files.findIndex(f => f.file.name === title)
if (num == -1) return
num++

let name = file.aliases[0]
	.replaceAll("?", "")
	.replaceAll("#", "")
	.replaceAll(" / ", " - ")
	.replaceAll("/", "")
	.replaceAll("\\", "")
	.replaceAll("\"", "'")
	.replaceAll("[", "(")
	.replaceAll("]", ")")
	.replaceAll(":", ".")
	.replaceAll("*", "_")
	.replaceAll("<", "(")
	.replaceAll(">", ")")
if (name[0] === ".")
	name = name.replace(".", "")

title = title.substring(
  title.lastIndexOf(" (") + 2,
  title.lastIndexOf(" ")
)
title = `${name} (${title} ${num})`
if (title === file.file.name)
	return

await tp.app.fileManager.renameFile(
	file.file,
	`Art/content/${title}.md`
)
%>