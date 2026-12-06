# DX Notes for SDR#

Preview 0.1.0.0 for SDR# 1922 Beta, Windows x64 / .NET 10.

Keep searchable listening notes linked to saved IQ. Each note stores the tuned frequency, file and sample position, recording time when available, receiver alias, recording title and free-form text. Titles such as "Good Latin Night" and "Peru heard on 770" are metadata in the notebook; IQ filenames and IQ samples are left unchanged.

## Install

1. Finish recordings and close SDR# when convenient.
2. Extract the preview ZIP into the folder containing SDRSharp.exe, preserving its Plugins folder. The DLL belongs at `Plugins\SDRSharp.DXNotes\SDRSharp.DXNotes.dll`.
3. Keep just one DX Notes DLL in the installation. Store backups outside SDR#'s plugin search locations. Preserve your configuration and IQ recordings.
4. Open **Menu > Plugins > Navigation : DX Notes**.

The default compact panel has **Show DX Notes**, **Add Note**, a save status and the installed version. The full notebook can float or dock using SDR#'s normal controls. Uncheck **Use compact Show/Hide panel** to dock the larger notebook directly.

## Supported recording workflows

- **Saved IQ:** open WAV/RF64 IQ in SDR#'s Baseband File Player. IQ Review can remain installed; DX Notes uses the same tested native playback adapter and timestamp parser. Click Add Note during playback or while paused.
- **Live recording:** IQ Recorder and Scheduler 1.0.9 already supplies the recording index DX Notes needs. Add notes in the SDR# window actually receiving/recording that IQ. No Scheduler update is required by this preview. Earlier compatible recording-index versions may work but were not revalidated here.
- **Saved Live Rewind:** install Live Rewind **1.0.3.0 or later** for the note-position and jump-back bridge. First use **Save & Record**, wait for the kept file to appear, then add notes. Rewound and paused positions follow the listening cursor rather than the live edge.
- **Unsaved temporary rewind:** Notes refuses to attach a note to IQ scheduled for automatic deletion. Saving/starting recording remains your deliberate separate action. Notes does not save buffers, extend cycles, change schedules or start/stop a recorder.

The stock Baseband File Recorder and recordings made in another process are not active recording providers for DX Notes in this preview. Saved files can still be annotated later in Baseband File Player. A receiver child window needs DX Notes loaded in that window; its notebook can be shared with the other windows.

## Make and find notes

1. Click **Add Note** at the moment of interest. The file position and frequency are captured immediately, before you type.
2. Enter the text, receiver alias and recording title. Edits autosave approximately every half-second; **Save Now** also retries a failed save. Check the status for **Saved locally** before relying on a note. Close saves any final edit.
3. Search the notebook by text, frequency in kHz, UTC timestamp, receiver, title or filename. The latest edited notes appear first. Select one to see its full text and path; **Edit** changes it.
4. **Jump** seeks and tunes within the loaded IQ or the still-available saved rewind history. It preserves the current paused/playing state. A note outside the current loop releases that loop so the saved position is reachable.
5. For another saved recording, select **Baseband File Player** yourself and use **Open Selected IQ**, then Jump if needed. Notes does not switch a live source to file playback. It refuses out-of-band frequencies and incompatible positions.

Receiver/title fields below the list are defaults when you click **Use for New Notes**. **Describe Selected Recording** applies those fields to all current notes linked to the selected IQ file. They stay searchable without changing that file's name. To label an otherwise unannotated file, add a note and fill its receiver/title; the free-form text may be blank.

**Delete Note** removes it from the current list and keeps the IQ. **Reload** reads notes added in another SDR# window. Different note IDs are appended independently; if the same note is edited simultaneously, the latest timestamped revision is shown and prior revisions remain in the notebook.

## Time, persistence and portability

Sample positions are saved independently of UTC, so a note can still be revisited when a recording's absolute date is unknown. UTC filenames are read directly. Older dated-folder/local-time filenames use the Clock plugin's configured recording time zone and repeated-DST-hour preference, or the PC's local zone when no override exists. Unknown or ambiguous dates are shown as unknown; today's PC time is not substituted.

The default notebook is `%LOCALAPPDATA%\DXCentral\SDRSharpNotes`, shared by SDR# instances under that Windows user. Notes are functional user data in small JSON revision files, separate from the large IQ files. Each save writes and flushes a temporary file and atomically publishes a new revision. Prior revisions are retained. Keep a backup of this notebook as well as your recordings; deleting the SDR# plugin does not delete the notebook.

**Export** creates a portable JSON notebook of the current entries. **Import** merges those entries without duplicating identical revisions. Copy the IQ separately. **Relink Moved File** reconnects every note for that recording, retaining positions and labels. It checks the opening 4096 bytes of IQ payload before accepting a match; this is a small-prefix identity check, not a full-file integrity hash. Edited/re-encoded recordings require new notes. If several files begin with identical payloads, this check alone cannot prove they are the same recording.

For a portable/custom notebook location, set the `SDRSHARP_NOTES_FOLDER` environment variable before launching SDR#. Use a local writable folder. This preview does not provide automatic multi-PC synchronization. Import, relink and filesystem errors remain visible in the status; the original revision files are retained.

A live-edge note uses the most recently published recording position, which can lag the incoming audio during a storage stall. For a precise earlier moment, rewind to it in a saved buffer or saved recording before adding the note. No sound-card latency correction is claimed.

## Preview validation

See VALIDATION.json for the actual native SDR# checks and limits. They cover persisted revisions and restart loading, search, autosave, UTC/local-DST parsing, export/import, relinking, native file playback/loops, saved rewind capture mapping and sample-exact Scheduler output. Rewind bridge mapping is exercised using controlled native history/session state; an unattended physical receiver, NAS session and every tuning plugin are outside this validation pass. Try disposable/backup IQ first when evaluating a preview.

## Build and license

The source ZIP contains DXNotes plus its linked Shared and IQReview source files. Place those folders beside Airspy's VDK `lib` folder. Follow the VDK's SDR# test-install setup, then run `dotnet build -c Release` in DXNotes. SDK DLLs, SDR#, personal settings and recordings are not distributed here. IQ Review is not a DLL dependency.

See LICENSE.txt for Airspy's VDK license and ecosystem restriction. Keep the notice with redistributions.
