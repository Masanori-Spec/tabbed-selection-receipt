# TabbedSelectionReceipt v1.0

[配布ZIPをダウンロード](./TabbedSelectionReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration and regression receipts for Swing **JTabbedPane**: selected index, title identity, content identity, actual component visibility/parent and synchronous ChangeEvent history. Inserting or deleting tabs can move the selected index without changing its identity; deleting the selected tab can change identity with the same index. Null content, disabled tabs and content replacement create additional differences.

Example: after inserting a tab at index 0, selecting the old numerical index can select the wrong content. Replacing it with an explicit tab-title identity or content identity can preserve the intended selection. The first example finds one permitted change. This is not a new tab widget: native JTabbedPane is exercised, and a bounded differential planner emits a reproducible receipt and replay. Prior ListSelectionReceipt tests selection intervals, ButtonGroupReceipt model membership/pointer, CardSwitchReceipt card layout, LayeredPaneReceipt z-order, and TabReach physical binder divider positions; different APIs and goals.

## Offline use

Python 3.12 standard library, Linux OpenJDK 21.0.13.1 source-file launcher, headless Swing Metal look and feel, serial event-dispatch thread. No dependencies, live UI, arbitrary components, real input, files, or network required. Unsupported runtime/platform returns HOLD.

    python3 tabbed_selection.py plan examples/01-identity-select-after-insertion.json --out receipt.json --export replay
    python3 tabbed_selection.py check examples/01-identity-select-after-insertion.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir reproduced

Fresh output paths required. Successful export contains identical Python and Java replay sources, recipe, selected observations, full trace and fixture final canonical bytes/evidence JSON. HOLD produces no export. check reruns and compares canonical receipts. Exit 0 match/repair/verified, 2 invalid input/receipt mismatch, 3 HOLD.

## Contract and operations

Version 1; 1–8 steps, 1–4 fixtures, 1–60 views. Each step has old and 1–5 distinct choices, the first choice the proposed baseline. Operation {"op":"select_id","args":[1]}. Fixture has tabs (0–6 ordered entries [titleId,contentId,enabled01]), selected index -1 to tabCount−1. Title IDs 0–5 distinct, converted to synthetic names T0…T5. Content IDs 0–3 correspond to four distinct plain JPanels; -1 means null content, which may occur multiple times. Non-null content unique in initial state. enabled flag 0/1. All detached panels initially visible; insert tabs in fixture order then apply initial selection. Initial setup events omitted from trace. No custom models, listeners that mutate state, custom UI, icons, external text, user interface events, focus or screen display.

- noop, reset (new pane and four panel identities indexed by the same synthetic IDs; epoch increments; cumulative event count retained), clear (removeAll).
- insert(titleId,contentId,index), index 0..current count. Existing title guard. If the non-null content already belongs to the pane, the native insertTab removes the existing tab first and adjusts insertion index if needed. The new tab gets new title and default enabled, selection may move; only distinct title IDs admitted.
- remove_at(index), remove_id(titleId), remove_content(contentId): wrapper resolves exact title or first matching content (including null); then removeTabAt.
- select_index(index), select_id(titleId), select_content(contentId), model_select(index). -1 index clears selection, while -1 *content* means first null tab (guard if absent). model_select uses the actual default SingleSelectionModel. Only valid indices/−1 passed to native API.
- select_enabled(index): wrapper rejects a disabled tab, except −1 clears. Raw programmatic selection may select a disabled tab. enabled(index,flag) changes tab flag, not panel enabled.
- replace(index,contentId) / replace_id(titleId,contentId): setComponentAt, with null allowed and an existing other non-null content guarded. Same content no-op.

A guard is a verified retained state and no events, not a Java exception or a selected action. All guards are explicit local preconditions: missing title/content, invalid live index, duplicate title, disabled guard, existing content replacement. A measured visible/selection mismatch is valid diagnostic evidence, not necessarily a safe migration. Require the reference selected_tab/content/visible_members or selection_visible_agree to preserve the desired behavior. All valid and guarded stages are compared exactly against native output.

Observations have id, fixture, stage (0 initial, n after operation n), metric and target old/candidate/soft. At least one hard observation. Minimize changed choice sites, then changed observations vs proposed baseline, then lexicographic choice indices. Complete the entire first feasible edit depth; cap 1–10000 (default 10000) before completion causes hold_cap, including if some candidate at that depth worked. Unknown model/native disparity and unsupported runtime cause hold_native, including later candidates at the same depth. No feasible candidate yields hold_infeasible.

## Observations

- tabs = [titleID, contentID, Boolean enabled] per entry, selection (native selected index), selected_content (−1 for none and null), model_selected, visible and attached flags for all four fixed panels. pane_state groups these five underlying fields; epoch distinguishes reconstruction.
- tab_ids, tab_contents, tab_enabled; selected_tab (−1 means none), selected_tab_enabled, selected_is_null (selected null tab), no_selection, null_tab_ids, visible_members, visible_detached, selected_content_visible, selection_visible_agree, attached_tab_mismatch.
- events contain [kind, [tabs,selection,selected_content,visible,attached]] captured synchronously; kind model or pane. Counts and history: event_total, event_count, model_events, pane_events, event_kinds, event_selection_indices, event_selected_tabs/contents, event_visibility_mismatch, event_attachment_mismatch. Intermediate listener snapshots are different from after-operation state.
- selection_index_changed, selected_tab_changed, selected_content_changed, tabs_changed, visible_changed_ids, attached_changed_ids, state_changed/new_epoch, guard_retained, selection_identity_retained_index_shift, index_retained_identity_changed, content_changed_without_change_event, disabled_selected_programmatically, null_selection_retains_visible_member, clear_selection_hides_members, remove_content_restored_visible, move_reinsert, replacement_detaches_visible, eventless_state_change, requested_index/title/content (field requested_tab_id), status/result/ready, state (entire snapshot), diagnostic, output_hex/size_bytes (canonical native observation excluding status/ready).

## API and exact runtime observations

The Java documentation explains index-based SingleSelectionModel, insertTab/removeTabAt, selection APIs and recommends selection methods rather than direct visibility writes. All operations here use standard public APIs. With the pinned Metal/Java runtime, observed:
- First insertion auto-selects; insertion/removal before selection shifts index while retaining title/content. Selected-middle removal changes identity with same index and emits pane ChangeEvent without model index change. The removed component may still be attached during the synchronous listener, removed afterwards. Last selected removal changes index and yields model then pane event. Removal re-enables the detached component's visibility property.
- Model listener observes index state before pane's visibility reconciliation; pane listener may still observe a soon-to-be-detached child. Events are not proof that all UI state is final.
- Programmatic select may choose disabled tab. -1 selection can clear even if nonempty; selection by null chooses first null tab. A selected null tab can retain a previous visible member, while -1 clears it.
- setComponentAt may change selected content silently, with no selection ChangeEvent. Replacing the previously visible content while a null tab is selected may leave the detached component's visible flag true, and later switching to real content hides it. In the distinctive sequence null selection → replace previously visible C0 under its old tab → reinsert C0 under a new tab → select C0, selected_content is C0 but C0 is hidden. Selecting another real content then C0 restores visibility. These match a retained-display-token model inferred from public observations; not private field inspection or portable guarantee.
- No active display, actual input dispatch, keyboard navigation, UI delegate differences, focus, rendering, asynchronous event timing, subclass behaviors, or arbitrary content tested. Observed Metal event ordering/transient state is version-specific; never assume every selected component is visible. No performance or universal novelty claim.

See VALIDATION.md and verification/*.json. Official sources:
- [Java SE 21 JTabbedPane](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/JTabbedPane.html)
- [Java SE 21 SingleSelectionModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/SingleSelectionModel.html)

MIT, inherited notices retained.
