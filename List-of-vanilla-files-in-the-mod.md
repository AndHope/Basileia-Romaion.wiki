This is a list of vanilla files that are still kept in the mod, these file usually have some small changes from their vanilla versions and are either kept because they haven't been changed into custom files using inject/replace or they are kept because it is easier to maintain a copy compared to using inject/replace.

* cfd = check for deletion (these files should be checked to see if they can be deleted or not).
* cir = check if this file shouldn't be replaced with a custom file using inject/replace.
* emc = easier to maintain a copy.
* trv = to remove the vanilla version

# Common
## achievements
* base_achievements.txt (emc)
## ai_strategies
* 00_default_strategy.txt (not sure if it is easier to change to inject/replace)
* 01_admin_strategies.txt (not sure if it is easier to change to inject/replace)
* 02_diplomatic_strategies.txt (not sure if it is easier to change to inject/replace)
* 02_subject_diplomatic_strategies.txt (not sure if it is easier to change to inject/replace)
## character_templates
* fra2.txt (practically just a copy of the coutry_fra.txt file check if it needs to be overhault)
* garibaldi_template.txt (emc)
* historical_leaders_asia.txt (seems to be a copy of a file that has ones existed but no longer does (cfd))
## coat_of_arms
### template_list
* coa_templates.txt (emc)
## country_creation
* 00_releasable_countries.txt (emc)
## country_formation
* 00_formable_countries.txt (is kept because we want some vanilla formable to no longer be formable) (should still perhaps be touched up)
* 00_major_formables.txt (is kept because we want some vanilla formable to no longer be formable) (should still perhaps be touched up)
## customizable_localization
* 99_ru_custom_loc.txt (emc)
## dna_data.txt
(all of these seem to have once been vanilla files, but their vanilla ones no longer seem to exist (cfd) but be carefull there seem to be mod files that reference these dna's)
* 00_alfonso_1.txt
* 00_amadeo_1.txt
* 00_carlos_5.txt
* 00_gioacchimo_3.txt
* 00_jean_bourbon.txt
* 00_leopold_2.txt
* 00_manuel_2.txt
* 00_umberto_1.txt
## game_rules
* 00_game_rules.txt (cir)
## history
TODO
## journal_entries
* 00_central_and_south_america.txt (cir)
* 00_greek_nationalism.txt (cir)
* 00_italian_unification.txt (cir)
* 00_poland.txt (cir)
* 00_texas.txt (cir)
* 02_amazonas.txt (cir)
* 02_brazilian_nation_building.txt (cir)
* 02_caudillo.txt (cir)
* 02_coffee_and_milk.txt (cir)
* 02_gran_colombia.txt (cir)
* 02_paraguay.txt (cir)
* 02_peru_bolivia.txt (cir)
* 02_south_american_national_identity.txt (cir)
* 02_vargas.txt (cir)
## mobilization_options
* 00_mobilization_option.txt (emc)
## objectives
00_objective_tutorial.txt (emc)
01_player_objectives.txt (emc)
## on_actions
* 00_on_actions_yearly.txt (emc)
## parties
* agrarian_party.txt (cir)
* anarchist_party.txt (cir)
* communist_party.txt (cir)
* conservative_party.txt (cir)
* fascist_party.txt (cir)
* free_trade_party.txt (cir)
* liberal_party.txt (cir)
* military_party.txt (cir)
* radical_party.txt (cir)
* religious_party.txt (cir)
* social_democrats_party.txt (cir)
## production_methods
* 10_canals.txt (emc)
## script_values
* building_values.txt (emc)
* cultural_community_values.txt (emc)
## scripted_buttons
* 03_brazilian_amazon_scripted_buttons.txt (cfd)
* 03_paraguay_scripted_buttons.txt (cfd)
## scripted_effects
* 00_political_setup.txt (cir)
* 00_starting_inventions.txt (cir)
* 00_starting_pop_literacy.txt (cir)
* 00_starting_pop_wealth.txt (cir)
## Ship_name_definitions
* 99_ship_name_definitions_fallbacks.txt (cfd)
## static_modifiers
* 06_conscription_modifiers.txt (emc)
## technology
### eras
* 00_eras.txt (we want to override this file as we want to completely replace the vanilla eras)
### technologies
These files prevent vanilla technology from appearing in game, but perhaps this can be done in a better way.
* 10_production.txt (trv)
* 20_military.txt (trv)
* 30_society.txt (trv)
# events
* central_america_events.txt (trv) (cfd)
* german_unification.txt (trv) (cfd)
* italian_unification.txt (trv) (cfd)
* russia_events.txt (trv) (cfd)
* south_america_events.txt (trv) (cfd)
* texan_war_of_independence_events.txt (trv) (cfd)
## brazil
everything in this folder is a override of a vanilla file.
## gfx
TODO
# map_data
everything in this folder is a override of a vanilla file.
# music
## main_themes
* music.txt (cir)



