Legend of the Green Dragon contains several core functions. Most are used internally, and some facilitate the development of modules. It is important to document all of these publicly so that there is a reduction of queries on the DragonPrime Forums. Note that there may be several versions for each function as the core progresses.

# List of Core Functions

- [_curl](./#_curl)
- [_sock](./#_sock)
- [activate_buffs](./#activate_buffs)
- [activate_module](./#activate_module)
- [addcharstat](./#addcharstat)
- [addcommentary](./#addcommentary)
- [addnav](./#addnav)
- [addnav_notl](./#addnav_notl)
- [addnavheader](./#addnavheader)
- [[addnews](./#addnews)](./#[addnews](./#addnews))
- [addnews_for_user](./#addnews_for_user)
- [appendcount](./#appendcount)
- [appendlink](./#appendlink)
- [apply_bodyguard](./#apply_bodyguard)
- [apply_buff](./#apply_buff)
- [apply_companion](./#apply_companion)
- [apply_logdnet_bans](./#apply_logdnet_bans)
- [apply_skill](./#apply_skill)
- [apply_temp_stat](./#apply_temp_stat)
- [appoencode](./#appoencode)
- [arraytourl](./#arraytourl)
- [autosettarget](./#autosettarget)
- [backtrace_getType](./#backtrace_getType)
- [battle_badguy_attacks](./#battle_badguy_attacks)
- [battle_heal](./#battle_heal)
- [battle_player_attacks](./#battle_player_attacks)
- [battle_spawn](./#battle_spawn)
- [bell_rand](./#bell_rand)
- [blockmodule](./#blockmodule)
- [blocknav](./#blocknav)
- [buffbadguy](./#buffbadguy)
- [buildnavs](./#buildnavs)
- [calculate_buff_fields](./#calculate_buff_fields)
- [change_player_ctitle](./#change_player_ctitle)
- [change_player_name](./#change_player_name)
- [change_player_title](./#change_player_title)
- [char_cleanup](./#char_cleanup)
- [charstats](./#charstats)
- [check_temp_stat](./#check_temp_stat)
- [checkban](./#checkban)
- [checkday](./#checkday)
- [checknavs](./#checknavs)
- [check_su_access](./#check_su_access)
- [clan_nextrank](./#clan_nextrank)
- [clan_previousrank](./#clan_previousrank)
- [clanform](./#clanform)
- [clear_module_pref](./#clear_module_pref)
- [clear_module_settings](./#clear_module_settings)
- [clearnav](./#clearnav)
- [clearoutput](./#clearoutput)
- [clearsettings](./#clearsettings)
- [cmd_sanitize](./#cmd_sanitize)
- [code_array](./#code_array)
- [color_sanitize](./#color_sanitize)
- [comment_sanitize](./#comment_sanitize)
- [commentarylocs](./#commentarylocs)
- [commentdisplay](./#commentdisplay)
- [companionform](./#companionform)
- [comscroll_sanitize](./#comscroll_sanitize)
- [convertgametime](./#convertgametime)
- [count_viable_navs](./#count_viable_navs)
- [createarray](./#createarray)
- [create_db](./#create_db)
- [createstring](./#createstring)
- [datacache](./#datacache)
- [db_affected_rows](./#db_affected_rows)
- [db_error](./#db_error)
- [db_connect](./#db_connect)
- [db_fetch_assoc](./#db_fetch_assoc)
- [db_free_result](./#db_free_result)
- [db_get_server_version](./#db_get_server_version)
- [db_insert_id](./#db_insert_id)
- [db_num_rows](./#db_num_rows)
- [db_query](./#db_query)
- [&db_query_cached](./#&db_query_cached)
- [db_pconnect](./#db_pconnect)
- [db_prefix](./#db_prefix)
- [db_select_db](./#db_select_db)
- [db_table_exists](./#db_table_exists)
- [deactivate_module](./#deactivate_module)
- [debug](./#debug)
- [debuglog](./#debuglog)
- [descriptor_createsql](./#descriptor_createsql)
- [descriptor_sanitize_type](./#descriptor_sanitize_type)
- [descriptors](./#descriptors)
- [dhms](./#dhms)
- [display_table](./#display_table)
- [do_forced_nav](./#do_forced_nav)
- [dump_item](./#dump_item)
- [dump_item_ascode](./#dump_item_ascode)
- [e_rand](./#e_rand)
- [enable_translation](./#enable_translation)
- [event_sort](./#event_sort)
- [execute_ai_script](./#execute_ai_script)
- [exp_for_next_level](./#exp_for_next_level)
- [expire_buffs](./#expire_buffs)
- [fightnav](./#fightnav)
- [forest](./#forest)
- [forestdefeat](./#forestdefeat)
- [forestvictory](./#forestvictory)
- [full_sanitize](./#full_sanitize)
- [gamelog](./#gamelog)
- [gametime](./#gametime)
- [gametimedetails](./#gametimedetails)
- [get_all_module_prefs](./#get_all_module_prefs)
- [get_all_module_settings](./#get_all_module_settings)
- [get_all_tables](./#get_all_tables)
- [get_dk_title](./#get_dk_title)
- [get_module_info](./#get_module_info)
- [get_module_install_status](./#get_module_install_status)
- [get_module_objpref](./#get_module_objpref)
- [get_module_pref](./#get_module_pref)
- [get_module_setting](./#get_module_setting)
- [get_partner](./#get_partner)
- [get_player_basename](./#get_player_basename)
- [get_player_title](./#get_player_title)
- [get_racename](./#get_racename)
- [getcharstat](./#getcharstat)
- [getcharstat_value](./#getcharstat_value)
- [getcharstats](./#getcharstats)
- [getgametime](./#getgametime)
- [getmicrotime](./#getmicrotime)
- [getmount](./#getmount)
- [getmountname](./#getmountname)
- [getsetting](./#getsetting)
- [good_word_list](./#good_word_list)
- [handle_event](./#handle_event)
- [has_buff](./#has_buff)
- [holidayize](./#holidayize)
- [httpallget](./#httpallget)
- [httpallpost](./#httpallpost)
- [httpget](./#httpget)
- [httppost](./#httppost)
- [httppostisset](./#httppostisset)
- [httppostset](./#httppostset)
- [httpset](./#httpset)
- [increment_module_objpref](./#increment_module_objpref)
- [increment_module_pref](./#increment_module_pref)
- [increment_module_setting](./#increment_module_setting)
- [increment_specialty](./#increment_specialty)
- [injectcommentary](./#injectcommentary)
- [injectmodule](./#injectmodule)
- [injectrawcomment](./#injectrawcomment)
- [injectsystemcomment](./#injectsystemcomment)
- [install_module](./#install_module)
- [invalidatedatacache](./#invalidatedatacache)
- [is_blocked](./#is_blocked)
- [is_buff_active](./#is_buff_active)
- [is_email](./#is_email)
- [is_module_active](./#is_module_active)
- [is_module_installed](./#is_module_installed)
- [is_new_day](./#is_new_day)
- [load_ai_script](./#load_ai_script)
- [load_module_prefs](./#load_module_prefs)
- [load_module_settings](./#load_module_settings)
- [loadsettings](./#loadsettings)
- [loadtemplate](./#loadtemplate)
- [logd_error_handler](./#logd_error_handler)
- [logd_error_notify](./#logd_error_notify)
- [logdnet_sanitize](./#logdnet_sanitize)
- [lookup_user](./#lookup_user)
- [lotgdsort](./#lotgdsort)
- [maillink](./#maillink)
- [make_seed](./#make_seed)
- [makecachetempname](./#makecachetempname)
- [mass_module_prepare](./#mass_module_prepare)
- [massinvalidate](./#massinvalidate)
- [module_addeventhook](./#module_addeventhook)
- [module_addhook](./#module_addhook)
- [module_addhook_priority](./#module_addhook_priority)
- [module_check_requirements](./#module_check_requirements)
- [module_collect_events](./#module_collect_events)
- [module_compare_versions](./#module_compare_versions)
- [module_condition](./#module_condition)
- [module_do_event](./#module_do_event)
- [module_drophook](./#module_drophook)
- [module_delete_objprefs](./#module_delete_objprefs)
- [module_delete_userprefs](./#module_delete_userprefs)
- [module_display_events](./#module_display_events)
- [module_editor_navs](./#module_editor_navs)
- [module_events](./#module_events)
- [module_objpref_edit](./#module_objpref_edit)
- [module_sem_acquire](./#module_sem_acquire)
- [module_sem_release](./#module_sem_release)
- [module_status](./#module_status)
- [module_wipehooks](./#module_wipehooks)
- [modulehook](./#modulehook)
- [modulename_sanitize](./#modulename_sanitize)
- [motd_admin](./#motd_admin)
- [motd_del](./#motd_del)
- [motd_form](./#motd_form)
- [motd_poll_form](./#motd_poll_form)
- [motditem](./#motditem)
- [motdlink](./#motdlink)
- [mountform](./#mountform)
- [myDefine](./#myDefine)
- [nasty_word_list](./#nasty_word_list)
- [navcount](./#navcount)
- [newline_sanitize](./#newline_sanitize)
- [nltoappon](./#nltoappon)
- [output](./#output)
- [output_array](./#output_array)
- [output_notl](./#output_notl)
- [page_footer](./#page_footer)
- [page_header](./#page_header)
- [payment_error](./#payment_error)
- [php_generic_environment](./#php_generic_environment)
- [pollitem](./#pollitem)
- [popup](./#popup)
- [popup_footer](./#popup_footer)
- [popup_header](./#popup_header)
- [postparse](./#postparse)
- [prepare_companions](./#prepare_companions)
- [prepare_fight](./#prepare_fight)
- [prepare_template](./#prepare_template)
- [prevent_colors](./#prevent_colors)
- [private_addnav](./#private_addnav)
- [process_dmgshield](./#process_dmgshield)
- [process_lifetaps](./#process_lifetaps)
- [pullurl](./#pullurl)
- [pvpdefeat](./#pvpdefeat)
- [pvplist](./#pvplist)
- [pvpvictory](./#pvpvictory)
- [pvpwarning](./#pvpwarning)
- [r_rand](./#r_rand)
- [rawoutput](./#rawoutput)
- [redirect](./#redirect)
- [register_global](./#register_global)
- [relativedate](./#relativedate)
- [reltime](./#reltime)
- [report_companion_move](./#report_companion_move)
- [report_power_move](./#report_power_move)
- [require_once](./#require_once)
- [restore_buff_fields](./#restore_buff_fields)
- [restore_temp_stats](./#restore_temp_stats)
- [return_bytes](./#return_bytes)
- [rollcompaniondamage](./#rollcompaniondamage)
- [rolldamage](./#rolldamage)
- [safeescape](./#safeescape)
- [sanitize](./#sanitize)
- [sanitize_colorname](./#sanitize_colorname)
- [sanitize_html](./#sanitize_html)
- [sanitize_name](./#sanitize_name)
- [sanitize_uri](./#sanitize_uri)
- [savesetting](./#savesetting)
- [saveuser](./#saveuser)
- [secondstonextgameday](./#secondstonextgameday)
- [select_taunt](./#select_taunt)
- [select_taunt_array](./#select_taunt_array)
- [set_block_new_navs](./#set_block_new_navs)
- [set_block_new_output](./#set_block_new_output)
- [set_magic_quotes](./#set_magic_quotes)
- [set_module_objpref](./#set_module_objpref)
- [set_module_pref](./#set_module_pref)
- [set_module_setting](./#set_module_setting)
- [setcharstat](./#setcharstat)
- [setup_target](./#setup_target)
- [show_backtrace](./#show_backtrace)
- [show_bitfield](./#show_bitfield)
- [show_enemies](./#show_enemies)
- [show_word_list](./#show_word_list)
- [showform](./#showform)
- [soap](./#soap)
- [spell](./#spell)
- [sprintf_translate](./#sprintf_translate)
- [sql_error](./#sql_error)
- [strip_all_buffs](./#strip_all_buffs)
- [strip_buff](./#strip_buff)
- [stripslashes_array](./#stripslashes_array)
- [stripslashes_deep](./#stripslashes_deep)
- [substitute](./#substitute)
- [substitute_array](./#substitute_array)
- [superusernav](./#superusernav)
- [suspend_buffs](./#suspend_buffs)
- [suspend_buff_by_name](./#suspend_buff_by_name)
- [suspend_companions](./#suspend_companions)
- [suspend_temp_stats](./#suspend_temp_stats)
- [synctable](./#synctable)
- [systemmail](./#systemmail)
- [table_create_descriptor](./#table_create_descriptor)
- [table_create_from_descriptor](./#table_create_from_descriptor)
- [talkform](./#talkform)
- [templatereplace](./#templatereplace)
- [tip](./#tip)
- [title_help](./#title_help)
- [tl](./#tl)
- [tlbutton_clear](./#tlbutton_clear)
- [tlbutton_pop](./#tlbutton_pop)
- [tlbutton_push](./#tlbutton_push)
- [tlschema](./#tlschema)
- [translate](./#translate)
- [translate_inline](./#translate_inline)
- [translate_loadnamespace](./#translate_loadnamespace)
- [translate_mail](./#translate_mail)
- [translator_check_collect_texts](./#translator_check_collect_texts)
- [translator_page](./#translator_page)
- [translator_setup](./#translator_setup)
- [translator_uri](./#translator_uri)
- [unblockmodule](./#unblockmodule)
- [unblocknav](./#unblocknav)
- [uninstall_module](./#uninstall_module)
- [urltoarray](./#urltoarray)
- [unsuspend_buff_by_name](./#unsuspend_buff_by_name)
- [unsuspend_buffs](./#unsuspend_buffs)
- [unsuspend_companions](./#unsuspend_companions)
- [updatedatacache](./#updatedatacache)
- [valid_dk_title](./#valid_dk_title)
- [viewcommentary](./#viewcommentary)
- [villagenav](./#villagenav)
- [wipe_charstats](./#wipe_charstats)
- [writelog](./#writelog)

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

## [addnews](./#addnews)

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
