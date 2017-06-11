This page provides a checklist of client compatibility with `PRT` and a specific version of Plex Media Server.  Please help contribute if you have access to a client not listed below.

## Plex Media Server v1.7.2

### Client Testing
|Client Name|Client Version|Working|Tested By|Notes|
|-----------|--------------|-------|---------|-----|
| Plex Web  | `3.7.0`      | yes      | Liviy |      |
| iOS  | `4.12.1`      | yes      | Liviy |     |
| PMP (Fedora)  | `1.2.2-1`      | yes      | Liviy |     |
| PMP (Windows 10)  | `1.3.2.657`      | yes      | Liviy |     |
| Android (mobile) | `5.10.2.354`      | mostly      | Liviy | Experiencing forward skipping and always goes to 20mbps, could be player or PMS/PRT |
| PS4 Plex App  | `3.3.1/PS4 01.40`      | has seeking issues      | Liviy | On seeking the old ssh sessions stay active and slowly run up number of active threads across nodes eventuating on cpu waits even with direct play/stream |

### General Function Issues
|Function Name|Issue|Identified By|Notes|
|-------------|-----|-------------|-----|
|EasyAudio|HD Audio conversion fails|Liviy|It fails due to the spacing in the path which it creates, still to test without PRT but suspect it's a PMS bug|
|Gracenote|Music library takes long time to scan and has lots of errors|Liviy|It eventually completes and I haven't noticed these errors before still investigating|