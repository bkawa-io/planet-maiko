# Test & lint baseline (upstream, before fork changes)

Recorded 2026-12-24 on branch 0.1-baseline. Python 3.12 (uv), Node 22.

- `npm run build`: passes.
- `npm run lint`: 82 errors, 5 warnings (pre-existing upstream).
- `pytest`: 2 collection errors + 38 failed, 74 passed (with the 2 broken files ignored).

Rule for every step until step 0.3 lands: **do not add new failures or lint errors.** Compare against the lists below.

## Collection errors (tests import code that upstream deleted)

- `tests/test_auto_investigate.py`
- `tests/test_conflicts.py`

## Failing tests

- `tests/test_api.py::test_diff_comment_create_and_list`
- `tests/test_api.py::test_diff_comment_delete_only_drafts`
- `tests/test_api.py::test_agent_authored_comment`
- `tests/test_api.py::test_request_changes_requires_drafts`
- `tests/test_conflict_dedup.py::test_conflict_key_is_order_independent`
- `tests/test_conflict_dedup.py::test_pupdate_id_fits_in_column`
- `tests/test_conflict_dedup.py::test_already_escalated_respects_dismissal_grace_window`
- `tests/test_conflict_dedup.py::test_already_escalated_treats_active_pupdate_as_escalated`
- `tests/test_conflict_dedup.py::test_already_escalated_returns_false_when_missing`
- `tests/test_e2e_flow.py::TestFullAgentLifecycle::test_lifecycle`
- `tests/test_e2e_flow.py::TestBrainCycle::test_brain_cycle_runs_all_phases`
- `tests/test_e2e_flow.py::TestBrainCycle::test_brain_cycle_processes_signals`
- `tests/test_e2e_flow.py::TestConflictDetection::test_union_find_basic_clustering`
- `tests/test_e2e_flow.py::TestConflictDetection::test_union_find_disjoint_clusters`
- `tests/test_e2e_flow.py::TestConflictDetection::test_union_find_single_element_is_own_root`
- `tests/test_e2e_flow.py::TestAPISmokeTests::test_assign_agent_full_flow`
- `tests/test_e2e_flow.py::TestAgentMonitor::test_process_agent_done_completes_task`
- `tests/test_e2e_flow.py::TestCorrelator::test_correlator_runs_without_error`
- `tests/test_e2e_flow.py::TestCustomSkills::test_cannot_delete_default_skill`
- `tests/test_learning.py::test_process_signals_creates_learning_from_signal`
- `tests/test_llm_triage_rate_limit.py::test_type_cache_collapses_same_type_pupdates_into_one_llm_call`
- `tests/test_llm_triage_rate_limit.py::test_cap_defers_when_many_distinct_types_burst`
- `tests/test_llm_triage_rate_limit.py::test_deferred_pupdates_get_handled_on_next_pass`
- `tests/test_llm_triage_rate_limit.py::test_llm_triage_disabled_short_circuits_without_calling`
- `tests/test_profiles.py::test_create_profile_adds_tech_suffix`
- `tests/test_scene.py::test_generate_returns_required_keys`
- `tests/test_scene.py::test_generate_correct_time_bucket`
- `tests/test_scene.py::test_generate_correct_season`
- `tests/test_scene.py::test_generate_holiday_specials`
- `tests/test_scene.py::test_generate_rain_weather_overlay`
- `tests/test_scene.py::test_generate_snow_weather_overlay`
- `tests/test_scene.py::test_generate_moon_at_night`
- `tests/test_scene.py::test_generate_sun_during_day`
- `tests/test_scene.py::test_generate_southern_hemisphere_season_flip`
- `tests/test_scene.py::test_generate_sleeping_outfit_at_night`
- `tests/test_scene.py::test_generate_christmas_specials`
- `tests/test_scene.py::test_generate_pride_specials`
- `tests/test_shutdown.py::test_prune_pupdates_drops_old_read_processed_activity`
