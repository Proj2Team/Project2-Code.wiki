Just figured out how to do this...

1. Copy and paste this code in headder

`<script language="JavaScript">`
	
`

	function checkUncheckAll(source) {

		checkboxes = document.getElementsByName('cb');
		
                for(checkbox in checkboxes)
		
                {	
		
                	checkboxes.item(checkbox).checked = source.checked;
		
                }
	
        }

`

`</script>`

2. Make sure all checkboxes you want to toggle have the name 'cb'

Example:

`<input type='checkbox' name='cb' value='eight'> 8:00am - 8:30am<br><br>`

3. Create a "Select All" checkbox (no name necessary). Include the toggle function in the html tag.

`<input type='checkbox' value='selectAll' onChange="checkUncheckAll(this)"> Select All <br><br>`