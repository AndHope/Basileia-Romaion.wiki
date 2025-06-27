# To access the value of a scripted progress bar:
`scope:journal_entry = {
   "scripted_bar_progress(br_hre_impending_revolution_1de_estate_progress_bar)" <= 45
}`

# How to store a scripted progress bar value in a var
`je:je_hre_impending_revolution = {
			set_global_variable = {
				name = test_var
				value = "scripted_bar_progress(br_hre_impending_revolution_1de_estate_progress_bar)"
			}
		}
		set_variable = {
			name = test_var_2
			value = global_var:test_var
		}`