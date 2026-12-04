# Firstlight Custom Tabs

Let people choose and reorder the tabs of your NativePHP Mobile app, within the tabs, locks and limits you declare.

It needs Firstlight 1.2 or later and NativePHP Mobile 4.9 or later.

## Platform support

Custom Tabs supports iOS and Android with the same PHP API. It is PHP only and draws with NativePHP's tab bar and Firstlight's controls, so its floors are theirs:

| | Minimum |
| --- | --- |
| iOS | iOS 18.2, the deployment target of NativePHP Mobile 4.9, Mobile UI 0.11 and Firstlight 1.2 |
| Android | Android 10, API level 29. NativePHP Mobile allows API 26, but Firstlight 1.2 raises it to 29 |
| PHP | 8.4 |
| NativePHP | `nativephp/mobile` 4.9, `nativephp/mobile-ui` 0.11, `firstlightui/nativephp` 1.2 |

### Differences between iOS and Android

- **Tab bar.** iOS always uses the system tab bar, with Liquid Glass on iOS 26 and later. On Android the bar is NativePHP's Material 3 navigation bar. With `->presentation('firstlight:tabs')` it becomes Firstlight's Material 3 bar, which hides while the keyboard is up and gets shorter in short windows. iOS ignores that option.
- **More.** Both platforms use Custom Tabs' own More screen, not UIKit's built-in More tab. On both, the bar holds at most 5 tabs, counting More. A tab opened from More is pushed onto the More tab's stack. NativePHP hides the bar on pushed screens by default (`hideOnPush`), so More's highlight shows again when the person goes back.
- **Editor.** On iOS, the editor is a SwiftUI list in edit mode: people drag the system reorder handle, and a long press does not lift a row. On Android, people can drag the handle straight away or long-press anywhere on the row; the row lifts and a haptic tick marks each place it passes. On both, locked tabs show a lock and can't be dragged.
- **VoiceOver and TalkBack.** Each row reads its label, section and position, such as "Inbox, Tab bar, 2 of 4", and "Locked" when locked. The actions are Move up, Move down and Move to More or Move to Tab bar. On iOS, VoiceOver's own Move up and Move down come from edit mode, and the handle also reads "Reorder Inbox, draggable". On Android all three are TalkBack actions. In a full bar, Move to Tab bar keeps the moved tab and sends the last movable tab to More. On the More screen, badges are read with the tab's name, such as "Inbox, 3". VoiceOver reads tab bar badges on every version. With Firstlight 1.2.0, TalkBack does not read a tab bar badge, the section headings can't be reached, and a move the bar's rules change is announced at the place the person asked for instead of where the tab ended up. Firstlight 1.3.0-beta4 fixes these.
- **Icons.** Give each tab both icon names: an SF Symbol for iOS (`ios:`) and a Material icon for Android (`android:`).
- **Tab history after a change ([NativePHP/mobile-air#737](https://github.com/NativePHP/mobile-air/issues/737)).** iOS ties each tab's navigation history to its position in the bar, so a tab that moves goes back to its first screen once, when the person taps Done. Tabs that don't move keep their screens. Android keeps no separate history per tab, so this doesn't happen there.
- **Highlighting More.** NativePHP's `TabBarOptions::highlight()` has no effect (#737). `CustomTabs::bar()` therefore returns a `TabBar` that marks More as active itself on screens that belong to a tab in More, on both platforms.

### Tested

Tested by hand on an iPhone 17 Pro simulator with iOS 27.0, with VoiceOver on, and on an Android emulator with Android 17 (API 37), with TalkBack 17 on. Not yet tested on the minimum OS versions or on physical devices.

```bash
composer require firstlightui/custom-tabs
```

See [Let people customise their tabs](https://firstlightui.dev/docs/how-to/let-people-customise-tabs) for the full recipe.

```php
use FirstlightUI\CustomTabs\Facades\CustomTabs;
use FirstlightUI\CustomTabs\TabSet;
use Native\Mobile\Edge\Layouts\Builders\Tab;

// AppServiceProvider::boot()
CustomTabs::define('main', fn (TabSet $tabs) => $tabs
    ->tab('home', Tab::link('Home', '/'))->locked()
    ->tab('inbox', Tab::link('Inbox', '/inbox'))
    ->tab('reports', Tab::link('Reports', '/reports'))->can('view-reports')
    ->tab('files', Tab::link('Files', '/files'))->inMoreByDefault()
    ->more(Tab::link('More', '/more')));

// In your layout
public function tabBar(NativeComponent $screen): ?TabBar
{
    return CustomTabs::bar('main');
}

// routes/mobile.php: the More screen at the More tab's URL, and the editor below it (/more/edit)
Route::customTabs('main', TabsLayout::class);
```

The More screen lists the tabs people moved out of the bar, with Edit in the navigation bar. The editor shows the bar and More as two sections of a Firstlight Reorder List: people drag tabs, or use the VoiceOver and TalkBack actions, and each move is checked against your rules at once. A tab dropped into a full bar pushes the last movable tab into More. Nothing is saved until Done; Reset to default asks first.

To put the editor in your own settings screen instead, extend `FirstlightUI\CustomTabs\Screens\EditorScreen`, or use `CustomTabs::preview()` and `CustomTabs::save()` with your own `<firstlight:reorder-list>`. The strings are in `lang/en/tabs.php`; publish them with `php artisan vendor:publish --tag=custom-tabs-lang`.

Free and MIT licensed.
