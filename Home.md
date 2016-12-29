`<div class="container">`
    `<div id="picklist" class="picklist"></div>`
`</div>`

`<script src="/scripts/widgets/picklist.widget.js"></script>`
`<script>`
    `$(document).ready(function () {`
        `var data = [`
            `{ Value: "1", Text: "Mexican" },`
            `{ Value: "2", Text: "Itialian" },`
            `{ Value: "3", Text: "Tai" },`
            `{ Value: "4", Text: "Japanese" },`
            `{ Value: "5", Text: "Chinese" },`
            `{ Value: "6", Text: "Indian" },`
            `{ Value: "7", Text: "American" },`
            `{ Value: "8", Text: "French" },`
        `];`

        `$("#picklist").PickList({`
            `Data: data,`
            `ActiveLabel: "Active",`
            `InactiveLabel: "Inactive"`
        `});`
    `});`
`</script>`