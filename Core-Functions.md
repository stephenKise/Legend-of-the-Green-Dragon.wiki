Legend of the Green Dragon contains several core functions. Most are used internally, and some facilitate the development of modules. It is important to document all of these publicly so that there is a reduction of queries on the DragonPrime Forums. Note that there may be several versions for each function as the core progresses.

*For now, the functions are barely documented. Please contribute when you can and fill in some of the unfulfilled functions!*
# List of Core Functions
- [_curl](./Core-Functions#_curl)
- [_sock](./Core-Functions#_sock)
- [activate_buffs](./Core-Functions#activate_buffs)
- [activate_module](./Core-Functions#activate_module)
- [addcharstat](./Core-Functions#addcharstat)
- [addcommentary](./Core-Functions#addcommentary)
- [addnav](./Core-Functions#addnav)
- [addnav_notl](./Core-Functions#addnav_notl)
- [addnavheader](./Core-Functions#addnavheader)
- [addnews](./Core-Functions#addnews)
- [addnews_for_user](./Core-Functions#addnews_for_user)
- [appendcount](./Core-Functions#appendcount)
- [appendlink](./Core-Functions#appendlink)
- [apply_bodyguard](./Core-Functions#apply_bodyguard)
- [apply_buff](./Core-Functions#apply_buff)
- [apply_companion](./Core-Functions#apply_companion)
- [apply_logdnet_bans](./Core-Functions#apply_logdnet_bans)
- [apply_skill](./Core-Functions#apply_skill)
- [apply_temp_stat](./Core-Functions#apply_temp_stat)
- [appoencode](./Core-Functions#appoencode)
- [arraytourl](./Core-Functions#arraytourl)
- [autosettarget](./Core-Functions#autosettarget)
- [backtrace_getType](./Core-Functions#backtrace_getType)
- [battle_badguy_attacks](./Core-Functions#battle_badguy_attacks)
- [battle_heal](./Core-Functions#battle_heal)
- [battle_player_attacks](./Core-Functions#battle_player_attacks)
- [battle_spawn](./Core-Functions#battle_spawn)
- [bell_rand](./Core-Functions#bell_rand)
- [blockmodule](./Core-Functions#blockmodule)
- [blocknav](./Core-Functions#blocknav)
- [buffbadguy](./Core-Functions#buffbadguy)
- [buildnavs](./Core-Functions#buildnavs)
- [calculate_buff_fields](./Core-Functions#calculate_buff_fields)
- [change_player_ctitle](./Core-Functions#change_player_ctitle)
- [change_player_name](./Core-Functions#change_player_name)
- [change_player_title](./Core-Functions#change_player_title)
- [char_cleanup](./Core-Functions#char_cleanup)
- [charstats](./Core-Functions#charstats)
- [check_temp_stat](./Core-Functions#check_temp_stat)
- [checkban](./Core-Functions#checkban)
- [checkday](./Core-Functions#checkday)
- [checknavs](./Core-Functions#checknavs)
- [check_su_access](./Core-Functions#check_su_access)
- [clan_nextrank](./Core-Functions#clan_nextrank)
- [clan_previousrank](./Core-Functions#clan_previousrank)
- [clanform](./Core-Functions#clanform)
- [clear_module_pref](./Core-Functions#clear_module_pref)
- [clear_module_settings](./Core-Functions#clear_module_settings)
- [clearnav](./Core-Functions#clearnav)
- [clearoutput](./Core-Functions#clearoutput)
- [clearsettings](./Core-Functions#clearsettings)
- [cmd_sanitize](./Core-Functions#cmd_sanitize)
- [code_array](./Core-Functions#code_array)
- [color_sanitize](./Core-Functions#color_sanitize)
- [comment_sanitize](./Core-Functions#comment_sanitize)
- [commentarylocs](./Core-Functions#commentarylocs)
- [commentdisplay](./Core-Functions#commentdisplay)
- [companionform](./Core-Functions#companionform)
- [comscroll_sanitize](./Core-Functions#comscroll_sanitize)
- [convertgametime](./Core-Functions#convertgametime)
- [count_viable_navs](./Core-Functions#count_viable_navs)
- [createarray](./Core-Functions#createarray)
- [create_db](./Core-Functions#create_db)
- [createstring](./Core-Functions#createstring)
- [datacache](./Core-Functions#datacache)
- [db_affected_rows](./Core-Functions#db_affected_rows)
- [db_error](./Core-Functions#db_error)
- [db_connect](./Core-Functions#db_connect)
- [db_fetch_assoc](./Core-Functions#db_fetch_assoc)
- [db_free_result](./Core-Functions#db_free_result)
- [db_get_server_version](./Core-Functions#db_get_server_version)
- [db_insert_id](./Core-Functions#db_insert_id)
- [db_num_rows](./Core-Functions#db_num_rows)
- [db_query](./Core-Functions#db_query)
- [&db_query_cached](./Core-Functions#&db_query_cached)
- [db_pconnect](./Core-Functions#db_pconnect)
- [db_prefix](./Core-Functions#db_prefix)
- [db_select_db](./Core-Functions#db_select_db)
- [db_table_exists](./Core-Functions#db_table_exists)
- [deactivate_module](./Core-Functions#deactivate_module)
- [debug](./Core-Functions#debug)
- [debuglog](./Core-Functions#debuglog)
- [descriptor_createsql](./Core-Functions#descriptor_createsql)
- [descriptor_sanitize_type](./Core-Functions#descriptor_sanitize_type)
- [descriptors](./Core-Functions#descriptors)
- [dhms](./Core-Functions#dhms)
- [display_table](./Core-Functions#display_table)
- [do_forced_nav](./Core-Functions#do_forced_nav)
- [dump_item](./Core-Functions#dump_item)
- [dump_item_ascode](./Core-Functions#dump_item_ascode)
- [e_rand](./Core-Functions#e_rand)
- [enable_translation](./Core-Functions#enable_translation)
- [event_sort](./Core-Functions#event_sort)
- [execute_ai_script](./Core-Functions#execute_ai_script)
- [exp_for_next_level](./Core-Functions#exp_for_next_level)
- [expire_buffs](./Core-Functions#expire_buffs)
- [fightnav](./Core-Functions#fightnav)
- [forest](./Core-Functions#forest)
- [forestdefeat](./Core-Functions#forestdefeat)
- [forestvictory](./Core-Functions#forestvictory)
- [full_sanitize](./Core-Functions#full_sanitize)
- [gamelog](./Core-Functions#gamelog)
- [gametime](./Core-Functions#gametime)
- [gametimedetails](./Core-Functions#gametimedetails)
- [get_all_module_prefs](./Core-Functions#get_all_module_prefs)
- [get_all_module_settings](./Core-Functions#get_all_module_settings)
- [get_all_tables](./Core-Functions#get_all_tables)
- [get_dk_title](./Core-Functions#get_dk_title)
- [get_module_info](./Core-Functions#get_module_info)
- [get_module_install_status](./Core-Functions#get_module_install_status)
- [get_module_objpref](./Core-Functions#get_module_objpref)
- [get_module_pref](./Core-Functions#get_module_pref)
- [get_module_setting](./Core-Functions#get_module_setting)
- [get_partner](./Core-Functions#get_partner)
- [get_player_basename](./Core-Functions#get_player_basename)
- [get_player_title](./Core-Functions#get_player_title)
- [get_racename](./Core-Functions#get_racename)
- [getcharstat](./Core-Functions#getcharstat)
- [getcharstat_value](./Core-Functions#getcharstat_value)
- [getcharstats](./Core-Functions#getcharstats)
- [getgametime](./Core-Functions#getgametime)
- [getmicrotime](./Core-Functions#getmicrotime)
- [getmount](./Core-Functions#getmount)
- [getmountname](./Core-Functions#getmountname)
- [getsetting](./Core-Functions#getsetting)
- [good_word_list](./Core-Functions#good_word_list)
- [handle_event](./Core-Functions#handle_event)
- [has_buff](./Core-Functions#has_buff)
- [holidayize](./Core-Functions#holidayize)
- [httpallget](./Core-Functions#httpallget)
- [httpallpost](./Core-Functions#httpallpost)
- [httpget](./Core-Functions#httpget)
- [httppost](./Core-Functions#httppost)
- [httppostisset](./Core-Functions#httppostisset)
- [httppostset](./Core-Functions#httppostset)
- [httpset](./Core-Functions#httpset)
- [increment_module_objpref](./Core-Functions#increment_module_objpref)
- [increment_module_pref](./Core-Functions#increment_module_pref)
- [increment_module_setting](./Core-Functions#increment_module_setting)
- [increment_specialty](./Core-Functions#increment_specialty)
- [injectcommentary](./Core-Functions#injectcommentary)
- [injectmodule](./Core-Functions#injectmodule)
- [injectrawcomment](./Core-Functions#injectrawcomment)
- [injectsystemcomment](./Core-Functions#injectsystemcomment)
- [install_module](./Core-Functions#install_module)
- [invalidatedatacache](./Core-Functions#invalidatedatacache)
- [is_blocked](./Core-Functions#is_blocked)
- [is_buff_active](./Core-Functions#is_buff_active)
- [is_email](./Core-Functions#is_email)
- [is_module_active](./Core-Functions#is_module_active)
- [is_module_installed](./Core-Functions#is_module_installed)
- [is_new_day](./Core-Functions#is_new_day)
- [load_ai_script](./Core-Functions#load_ai_script)
- [load_module_prefs](./Core-Functions#load_module_prefs)
- [load_module_settings](./Core-Functions#load_module_settings)
- [loadsettings](./Core-Functions#loadsettings)
- [loadtemplate](./Core-Functions#loadtemplate)
- [logd_error_handler](./Core-Functions#logd_error_handler)
- [logd_error_notify](./Core-Functions#logd_error_notify)
- [logdnet_sanitize](./Core-Functions#logdnet_sanitize)
- [lookup_user](./Core-Functions#lookup_user)
- [lotgdsort](./Core-Functions#lotgdsort)
- [maillink](./Core-Functions#maillink)
- [make_seed](./Core-Functions#make_seed)
- [makecachetempname](./Core-Functions#makecachetempname)
- [mass_module_prepare](./Core-Functions#mass_module_prepare)
- [massinvalidate](./Core-Functions#massinvalidate)
- [module_addeventhook](./Core-Functions#module_addeventhook)
- [module_addhook](./Core-Functions#module_addhook)
- [module_addhook_priority](./Core-Functions#module_addhook_priority)
- [module_check_requirements](./Core-Functions#module_check_requirements)
- [module_collect_events](./Core-Functions#module_collect_events)
- [module_compare_versions](./Core-Functions#module_compare_versions)
- [module_condition](./Core-Functions#module_condition)
- [module_do_event](./Core-Functions#module_do_event)
- [module_drophook](./Core-Functions#module_drophook)
- [module_delete_objprefs](./Core-Functions#module_delete_objprefs)
- [module_delete_userprefs](./Core-Functions#module_delete_userprefs)
- [module_display_events](./Core-Functions#module_display_events)
- [module_editor_navs](./Core-Functions#module_editor_navs)
- [module_events](./Core-Functions#module_events)
- [module_objpref_edit](./Core-Functions#module_objpref_edit)
- [module_sem_acquire](./Core-Functions#module_sem_acquire)
- [module_sem_release](./Core-Functions#module_sem_release)
- [module_status](./Core-Functions#module_status)
- [module_wipehooks](./Core-Functions#module_wipehooks)
- [modulehook](./Core-Functions#modulehook)
- [modulename_sanitize](./Core-Functions#modulename_sanitize)
- [motd_admin](./Core-Functions#motd_admin)
- [motd_del](./Core-Functions#motd_del)
- [motd_form](./Core-Functions#motd_form)
- [motd_poll_form](./Core-Functions#motd_poll_form)
- [motditem](./Core-Functions#motditem)
- [motdlink](./Core-Functions#motdlink)
- [mountform](./Core-Functions#mountform)
- [myDefine](./Core-Functions#myDefine)
- [nasty_word_list](./Core-Functions#nasty_word_list)
- [navcount](./Core-Functions#navcount)
- [newline_sanitize](./Core-Functions#newline_sanitize)
- [nltoappon](./Core-Functions#nltoappon)
- [output](./Core-Functions#output)
- [output_array](./Core-Functions#output_array)
- [output_notl](./Core-Functions#output_notl)
- [page_footer](./Core-Functions#page_footer)
- [page_header](./Core-Functions#page_header)
- [payment_error](./Core-Functions#payment_error)
- [php_generic_environment](./Core-Functions#php_generic_environment)
- [pollitem](./Core-Functions#pollitem)
- [popup](./Core-Functions#popup)
- [popup_footer](./Core-Functions#popup_footer)
- [popup_header](./Core-Functions#popup_header)
- [postparse](./Core-Functions#postparse)
- [prepare_companions](./Core-Functions#prepare_companions)
- [prepare_fight](./Core-Functions#prepare_fight)
- [prepare_template](./Core-Functions#prepare_template)
- [prevent_colors](./Core-Functions#prevent_colors)
- [private_addnav](./Core-Functions#private_addnav)
- [process_dmgshield](./Core-Functions#process_dmgshield)
- [process_lifetaps](./Core-Functions#process_lifetaps)
- [pullurl](./Core-Functions#pullurl)
- [pvpdefeat](./Core-Functions#pvpdefeat)
- [pvplist](./Core-Functions#pvplist)
- [pvpvictory](./Core-Functions#pvpvictory)
- [pvpwarning](./Core-Functions#pvpwarning)
- [r_rand](./Core-Functions#r_rand)
- [rawoutput](./Core-Functions#rawoutput)
- [redirect](./Core-Functions#redirect)
- [register_global](./Core-Functions#register_global)
- [relativedate](./Core-Functions#relativedate)
- [reltime](./Core-Functions#reltime)
- [report_companion_move](./Core-Functions#report_companion_move)
- [report_power_move](./Core-Functions#report_power_move)
- [require_once](./Core-Functions#require_once)
- [restore_buff_fields](./Core-Functions#restore_buff_fields)
- [restore_temp_stats](./Core-Functions#restore_temp_stats)
- [return_bytes](./Core-Functions#return_bytes)
- [rollcompaniondamage](./Core-Functions#rollcompaniondamage)
- [rolldamage](./Core-Functions#rolldamage)
- [safeescape](./Core-Functions#safeescape)
- [sanitize](./Core-Functions#sanitize)
- [sanitize_colorname](./Core-Functions#sanitize_colorname)
- [sanitize_html](./Core-Functions#sanitize_html)
- [sanitize_name](./Core-Functions#sanitize_name)
- [sanitize_uri](./Core-Functions#sanitize_uri)
- [savesetting](./Core-Functions#savesetting)
- [saveuser](./Core-Functions#saveuser)
- [secondstonextgameday](./Core-Functions#secondstonextgameday)
- [select_taunt](./Core-Functions#select_taunt)
- [select_taunt_array](./Core-Functions#select_taunt_array)
- [set_block_new_navs](./Core-Functions#set_block_new_navs)
- [set_block_new_output](./Core-Functions#set_block_new_output)
- [set_magic_quotes](./Core-Functions#set_magic_quotes)
- [set_module_objpref](./Core-Functions#set_module_objpref)
- [set_module_pref](./Core-Functions#set_module_pref)
- [set_module_setting](./Core-Functions#set_module_setting)
- [setcharstat](./Core-Functions#setcharstat)
- [setup_target](./Core-Functions#setup_target)
- [show_backtrace](./Core-Functions#show_backtrace)
- [show_bitfield](./Core-Functions#show_bitfield)
- [show_enemies](./Core-Functions#show_enemies)
- [show_word_list](./Core-Functions#show_word_list)
- [showform](./Core-Functions#showform)
- [soap](./Core-Functions#soap)
- [spell](./Core-Functions#spell)
- [sprintf_translate](./Core-Functions#sprintf_translate)
- [sql_error](./Core-Functions#sql_error)
- [strip_all_buffs](./Core-Functions#strip_all_buffs)
- [strip_buff](./Core-Functions#strip_buff)
- [stripslashes_array](./Core-Functions#stripslashes_array)
- [stripslashes_deep](./Core-Functions#stripslashes_deep)
- [substitute](./Core-Functions#substitute)
- [substitute_array](./Core-Functions#substitute_array)
- [superusernav](./Core-Functions#superusernav)
- [suspend_buffs](./Core-Functions#suspend_buffs)
- [suspend_buff_by_name](./Core-Functions#suspend_buff_by_name)
- [suspend_companions](./Core-Functions#suspend_companions)
- [suspend_temp_stats](./Core-Functions#suspend_temp_stats)
- [synctable](./Core-Functions#synctable)
- [systemmail](./Core-Functions#systemmail)
- [table_create_descriptor](./Core-Functions#table_create_descriptor)
- [table_create_from_descriptor](./Core-Functions#table_create_from_descriptor)
- [talkform](./Core-Functions#talkform)
- [templatereplace](./Core-Functions#templatereplace)
- [tip](./Core-Functions#tip)
- [title_help](./Core-Functions#title_help)
- [tl](./Core-Functions#tl)
- [tlbutton_clear](./Core-Functions#tlbutton_clear)
- [tlbutton_pop](./Core-Functions#tlbutton_pop)
- [tlbutton_push](./Core-Functions#tlbutton_push)
- [tlschema](./Core-Functions#tlschema)
- [translate](./Core-Functions#translate)
- [translate_inline](./Core-Functions#translate_inline)
- [translate_loadnamespace](./Core-Functions#translate_loadnamespace)
- [translate_mail](./Core-Functions#translate_mail)
- [translator_check_collect_texts](./Core-Functions#translator_check_collect_texts)
- [translator_page](./Core-Functions#translator_page)
- [translator_setup](./Core-Functions#translator_setup)
- [translator_uri](./Core-Functions#translator_uri)
- [unblockmodule](./Core-Functions#unblockmodule)
- [unblocknav](./Core-Functions#unblocknav)
- [uninstall_module](./Core-Functions#uninstall_module)
- [urltoarray](./Core-Functions#urltoarray)
- [unsuspend_buff_by_name](./Core-Functions#unsuspend_buff_by_name)
- [unsuspend_buffs](./Core-Functions#unsuspend_buffs)
- [unsuspend_companions](./Core-Functions#unsuspend_companions)
- [updatedatacache](./Core-Functions#updatedatacache)
- [valid_dk_title](./Core-Functions#valid_dk_title)
- [viewcommentary](./Core-Functions#viewcommentary)
- [villagenav](./Core-Functions#villagenav)
- [wipe_charstats](./Core-Functions#wipe_charstats)
- [writelog](./Core-Functions#writelog)

# Documentation

## _curl

## _sock

## activate_buffs

## activate_module

## addcharstat

## addcommentary

## addnav

## addnav_notl

## addnavheader

## addnews
### 1.1.2
`function addnews(string $text [, string $sprintf_translate1 [, string $sprintf_translate2...], bool $hidefrombio])`

Passes variables on to [addnews_for_user()](./Core-Functions#addnews_for_user) and sets the user as being the current user.
### Current
`function addnews(string $text, array $options = [])`

Posts a news message (`$text`) for the current user, or the account id stated with `$options['acctid']`. Setting `$options['date']` will change the time of which the news message is posted. Any value passed into `$options` without a key will replace bits in the `$text`.
## addnews_for_user

## appendcount

## appendlink

## apply_bodyguard

## apply_buff

## apply_companion

## apply_logdnet_bans

## apply_skill

## apply_temp_stat

## appoencode

## arraytourl

## autosettarget

## backtrace_getType

## battle_badguy_attacks

## battle_heal

## battle_player_attacks

## battle_spawn

## bell_rand

## blockmodule

## blocknav

## buffbadguy

## buildnavs

## calculate_buff_fields

## change_player_ctitle

## change_player_name

## change_player_title

## char_cleanup

## charstats

## check_temp_stat

## checkban

## checkday

## checknavs

## check_su_access

## clan_nextrank

## clan_previousrank

## clanform

## clear_module_pref

## clear_module_settings

## clearnav

## clearoutput

## clearsettings

## cmd_sanitize

## code_array

## color_sanitize

## comment_sanitize

## commentarylocs

## commentdisplay

## companionform

## comscroll_sanitize

## convertgametime

## count_viable_navs

## createarray

## create_db

## createstring

## datacache

## db_affected_rows

## db_error

## db_connect

## db_fetch_assoc

## db_free_result

## db_get_server_version

## db_insert_id

## db_num_rows

## db_query

## &db_query_cached

## db_pconnect

## db_prefix

## db_select_db

## db_table_exists

## deactivate_module

## debug

## debuglog

## descriptor_createsql

## descriptor_sanitize_type

## descriptors

## dhms

## display_table

## do_forced_nav

## dump_item

## dump_item_ascode

## e_rand

## enable_translation

## event_sort

## execute_ai_script

## exp_for_next_level

## expire_buffs

## fightnav

## forest

## forestdefeat

## forestvictory

## full_sanitize

## gamelog

## gametime

## gametimedetails

## get_all_module_prefs

## get_all_module_settings

## get_all_tables

## get_dk_title

## get_module_info

## get_module_install_status

## get_module_objpref

## get_module_pref

## get_module_setting

## get_partner
### 1.1.2
`function get_partner($player=false)`
Returns the name of `marriedto` for the current user if true, or the default setting of bard or maid depending on the current user's sex.

### Current
`function get_partner(int $player = 0) :string`
Selects the `marriedto` field from the target player id and will return the name of their marriage partner. This will clean the `marriedto` field if their spouse cannot be found.

## get_player_basename

## get_player_title

## get_racename

## getcharstat

## getcharstat_value

## getcharstats

## getgametime

## getmicrotime

## getmount

## getmountname

## getsetting

## good_word_list

## handle_event

## has_buff

## holidayize

## httpallget

## httpallpost

## httpget

## httppost

## httppostisset

## httppostset

## httpset

## increment_module_objpref

## increment_module_pref

## increment_module_setting

## increment_specialty

## injectcommentary

## injectmodule

## injectrawcomment

## injectsystemcomment

## install_module

## invalidatedatacache

## is_blocked

## is_buff_active

## is_email

## is_module_active

## is_module_installed

## is_new_day

## load_ai_script

## load_module_prefs

## load_module_settings

## loadsettings

## loadtemplate

## logd_error_handler

## logd_error_notify

## logdnet_sanitize

## lookup_user

## lotgdsort

## maillink

## make_seed

## makecachetempname

## mass_module_prepare

## massinvalidate

## module_addeventhook

## module_addhook

## module_addhook_priority

## module_check_requirements

## module_collect_events

## module_compare_versions

## module_condition

## module_do_event

## module_drophook

## module_delete_objprefs

## module_delete_userprefs

## module_display_events

## module_editor_navs

## module_events

## module_objpref_edit

## module_sem_acquire

## module_sem_release

## module_status

## module_wipehooks

## modulehook

## modulename_sanitize

## motd_admin

## motd_del

## motd_form

## motd_poll_form

## motditem

## motdlink

## mountform

## myDefine

## nasty_word_list

## navcount

## newline_sanitize

## nltoappon

## output

## output_array

## output_notl

## page_footer

## page_header

## payment_error

## php_generic_environment

## pollitem

## popup

## popup_footer

## popup_header

## postparse

## prepare_companions

## prepare_fight

## prepare_template

## prevent_colors

## private_addnav

## process_dmgshield

## process_lifetaps

## pullurl

## pvpdefeat

## pvplist

## pvpvictory

## pvpwarning

## r_rand

## rawoutput

## redirect

## register_global

## relativedate

## reltime

## report_companion_move

## report_power_move

## require_once

## restore_buff_fields

## restore_temp_stats

## return_bytes

## rollcompaniondamage

## rolldamage

## safeescape

## sanitize

## sanitize_colorname

## sanitize_html

## sanitize_name

## sanitize_uri

## savesetting

## saveuser

## secondstonextgameday

## select_taunt

## select_taunt_array

## set_block_new_navs

## set_block_new_output

## set_magic_quotes

## set_module_objpref

## set_module_pref

## set_module_setting

## setcharstat

## setup_target

## show_backtrace

## show_bitfield

## show_enemies

## show_word_list

## showform

## soap

## spell

## sprintf_translate

## sql_error

## strip_all_buffs

## strip_buff

## stripslashes_array

## stripslashes_deep

## substitute

## substitute_array

## superusernav

## suspend_buffs

## suspend_buff_by_name

## suspend_companions

## suspend_temp_stats

## synctable

## systemmail

## table_create_descriptor

## table_create_from_descriptor

## talkform

## templatereplace

## tip

## title_help

## tl

## tlbutton_clear

## tlbutton_pop

## tlbutton_push

## tlschema

## translate

## translate_inline

## translate_loadnamespace

## translate_mail

## translator_check_collect_texts

## translator_page

## translator_setup

## translator_uri

## unblockmodule

## unblocknav

## uninstall_module

## urltoarray

## unsuspend_buff_by_name

## unsuspend_buffs

## unsuspend_companions

## updatedatacache

## valid_dk_title

## viewcommentary

## villagenav

## wipe_charstats

## writelog
