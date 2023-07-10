[Ratatui](https://github.com/tui-rs-revival/ratatui) is a fork of [tui-rs](https://github.com/fdehau/tui-rs/), created to continue maintenance of the project.

Several options are available to migrate apps and libs:
- Use ratatui as a drop in replacement aliased as tui
- Replace ratatui fully
- Support both tui and ratatui (useful for libraries)

## Drop in replacement

The simplest approach to migrating to ratatui is to use it as drop in replacement for tui and updating the terminal libraries used (crossterm / termion). E.g.:

```toml
tui = { package = "ratatui", version = "0.21.0", features = ["crossterm"] }
crossterm = { version = "0.26.1" }
```

Or:

```toml
tui = { package = "ratatui", version = "0.21.0", default-features = false, features = ["termion"] }
termion = { version = "2.0" }
```

## Fully replace Tui with Ratatui

Most new code would instead use the following. To take this approach to migration requires find and replace `tui::`->`ratatui::` on the entire codebase.

```toml
ratatui = { version = "0.21.0" }
crossterm = { version = "0.26.1" }
```

## Support both tui and ratatui

For more complex scenarios where a library (or in some cases an app) needs to support both ratatui and maintain existing support for tui, it may be feasible to use feature flags to select whih library to use. See [tui-logger](https://github.com/gin66/tui-logger) for an example of this approach.

## Version comparison

The changes between versions are documented in the project's [CHANGELOG](https://github.com/tui-rs-revival/ratatui/blob/main/CHANGELOG.md)

<details>
<summary>
Public API differences (from tui 0.19 to ratatui 0.20.1):
</summary>

```diff
❯ cargo public-api diff ratatui-0.19.0-api..v0.20.1

Removed items from the public API
=================================
(none)

Changed items in the public API
===============================
-pub fn ratatui::buffer::Buffer::set_span<'a>(&mut self, x: u16, y: u16, span: &ratatui::text::Span<'a>, width: u16) -> (u16, u16)
+pub fn ratatui::buffer::Buffer::set_span(&mut self, x: u16, y: u16, span: &ratatui::text::Span<'_>, width: u16) -> (u16, u16)
-pub fn ratatui::buffer::Buffer::set_spans<'a>(&mut self, x: u16, y: u16, spans: &ratatui::text::Spans<'a>, width: u16) -> (u16, u16)
+pub fn ratatui::buffer::Buffer::set_spans(&mut self, x: u16, y: u16, spans: &ratatui::text::Spans<'_>, width: u16) -> (u16, u16)
-pub fn ratatui::layout::Layout::split(&self, area: ratatui::layout::Rect) -> alloc::vec::Vec<ratatui::layout::Rect>
+pub fn ratatui::layout::Layout::split(&self, area: ratatui::layout::Rect) -> alloc::rc::Rc<[ratatui::layout::Rect]>
-pub const fn ratatui::widgets::Borders::bits(&self) -> u32
+pub const fn ratatui::widgets::Borders::bits(&self) -> u8
-pub const fn ratatui::widgets::Borders::from_bits(bits: u32) -> core::option::Option<Self>
+pub const fn ratatui::widgets::Borders::from_bits(bits: u8) -> core::option::Option<Self>
-pub const fn ratatui::widgets::Borders::from_bits_truncate(bits: u32) -> Self
+pub const fn ratatui::widgets::Borders::from_bits_truncate(bits: u8) -> Self
-pub unsafe const fn ratatui::widgets::Borders::from_bits_unchecked(bits: u32) -> Self
+pub unsafe const fn ratatui::widgets::Borders::from_bits_unchecked(bits: u8) -> Self

Added items to the public API
=============================
+impl<W> crossterm::command::SynchronizedUpdate for ratatui::backend::CrosstermBackend<W> where W: std::io::Write + core::marker::Sized
+pub fn ratatui::backend::CrosstermBackend::sync_update<T>(&mut self, operations: impl core::ops::function::FnOnce(&mut W) -> T) -> core::result::Result<T, std::io::error::Error>
+pub fn ratatui::widgets::ListItem::width(&self) -> usize
+pub fn ratatui::widgets::TableState::offset(&self) -> usize
```

</details>

<details>
<summary>
Public API changes between ratatui 0.20.1 and 0.21.0
</summary>

```diff
❯ cargo public-api diff v0.20.1..v0.21.0

Removed items from the public API
=================================
-pub fn ratatui::style::Style::bg(self, color: ratatui::style::Color) -> ratatui::style::Style
-pub fn ratatui::style::Style::fg(self, color: ratatui::style::Color) -> ratatui::style::Style
-pub fn ratatui::style::Style::reset() -> ratatui::style::Style
-pub fn ratatui::terminal::Terminal<B>::resize(&mut self, area: ratatui::layout::Rect) -> std::io::error::Result<()>
-pub fn ratatui::terminal::Terminal<B>::resize(&mut self, area: ratatui::layout::Rect) -> std::io::error::Result<()>
-pub struct ratatui::terminal::Viewport
-impl ratatui::terminal::Viewport
-impl ratatui::terminal::Viewport
-pub fn ratatui::terminal::Viewport::fixed(area: ratatui::layout::Rect) -> ratatui::terminal::Viewport
-pub fn ratatui::terminal::Viewport::fixed(area: ratatui::layout::Rect) -> ratatui::terminal::Viewport
-impl<'a> core::iter::traits::collect::Extend<ratatui::text::Spans<'a>> for ratatui::text::Text<'a>
-impl<'a> core::iter::traits::collect::Extend<ratatui::text::Spans<'a>> for ratatui::text::Text<'a>
-pub fn ratatui::text::Text<'a>::extend<T: core::iter::traits::collect::IntoIterator<Item = ratatui::text::Spans<'a>>>(&mut self, iter: T)
-pub fn ratatui::text::Text<'a>::extend<T: core::iter::traits::collect::IntoIterator<Item = ratatui::text::Spans<'a>>>(&mut self, iter: T)
-pub fn ratatui::widgets::Block<'a>::title<T>(self, title: T) -> ratatui::widgets::Block<'a> where T: core::convert::Into<ratatui::text::Spans<'a>>
-pub struct ratatui::Viewport

Changed items in the public API
===============================
-pub ratatui::text::Text::lines: alloc::vec::Vec<ratatui::text::Spans<'a>>
+pub ratatui::text::Text::lines: alloc::vec::Vec<ratatui::text::Line<'a>>
-pub type ratatui::text::Text<'a>::Item = ratatui::text::Spans<'a>
+pub type ratatui::text::Text<'a>::Item = ratatui::text::Line<'a>
-pub fn ratatui::widgets::canvas::Context<'a>::print<T>(&mut self, x: f64, y: f64, spans: T) where T: core::convert::Into<ratatui::text::Spans<'a>>
+pub fn ratatui::widgets::canvas::Context<'a>::print<T>(&mut self, x: f64, y: f64, line: T) where T: core::convert::Into<ratatui::text::Line<'a>>
-pub fn ratatui::widgets::Axis<'a>::title<T>(self, title: T) -> ratatui::widgets::Axis<'a> where T: core::convert::Into<ratatui::text::Spans<'a>>
+pub fn ratatui::widgets::Axis<'a>::title<T>(self, title: T) -> ratatui::widgets::Axis<'a> where T: core::convert::Into<ratatui::text::Line<'a>>
-pub fn ratatui::widgets::LineGauge<'a>::label<T>(self, label: T) -> Self where T: core::convert::Into<ratatui::text::Spans<'a>>
+pub fn ratatui::widgets::LineGauge<'a>::label<T>(self, label: T) -> Self where T: core::convert::Into<ratatui::text::Line<'a>>
-pub fn ratatui::widgets::Tabs<'a>::new(titles: alloc::vec::Vec<ratatui::text::Spans<'a>>) -> ratatui::widgets::Tabs<'a>
+pub fn ratatui::widgets::Tabs<'a>::new<T>(titles: alloc::vec::Vec<T>) -> ratatui::widgets::Tabs<'a> where T: core::convert::Into<ratatui::text::Line<'a>>

Added items to the public API
=============================
+pub enum ratatui::backend::ClearType
+pub ratatui::backend::ClearType::AfterCursor
+pub ratatui::backend::ClearType::All
+pub ratatui::backend::ClearType::BeforeCursor
+pub ratatui::backend::ClearType::CurrentLine
+pub ratatui::backend::ClearType::UntilNewLine
+impl core::clone::Clone for ratatui::backend::ClearType
+pub fn ratatui::backend::ClearType::clone(&self) -> ratatui::backend::ClearType
+impl core::cmp::Eq for ratatui::backend::ClearType
+impl core::cmp::PartialEq<ratatui::backend::ClearType> for ratatui::backend::ClearType
+pub fn ratatui::backend::ClearType::eq(&self, other: &ratatui::backend::ClearType) -> bool
+impl core::fmt::Debug for ratatui::backend::ClearType
+pub fn ratatui::backend::ClearType::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl core::marker::Copy for ratatui::backend::ClearType
+impl core::marker::StructuralEq for ratatui::backend::ClearType
+impl core::marker::StructuralPartialEq for ratatui::backend::ClearType
+impl core::marker::Send for ratatui::backend::ClearType
+impl core::marker::Sync for ratatui::backend::ClearType
+impl core::marker::Unpin for ratatui::backend::ClearType
+impl core::panic::unwind_safe::RefUnwindSafe for ratatui::backend::ClearType
+impl core::panic::unwind_safe::UnwindSafe for ratatui::backend::ClearType
+impl<T, U> core::convert::Into<U> for ratatui::backend::ClearType where U: core::convert::From<T>
+pub fn ratatui::backend::ClearType::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::backend::ClearType where U: core::convert::Into<T>
+pub type ratatui::backend::ClearType::Error = core::convert::Infallible
+pub fn ratatui::backend::ClearType::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::backend::ClearType where U: core::convert::TryFrom<T>
+pub type ratatui::backend::ClearType::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::backend::ClearType::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::borrow::ToOwned for ratatui::backend::ClearType where T: core::clone::Clone
+pub type ratatui::backend::ClearType::Owned = T
+pub fn ratatui::backend::ClearType::clone_into(&self, target: &mut T)
+pub fn ratatui::backend::ClearType::to_owned(&self) -> T
+impl<T> core::any::Any for ratatui::backend::ClearType where T: 'static + core::marker::Sized
+pub fn ratatui::backend::ClearType::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::backend::ClearType where T: core::marker::Sized
+pub fn ratatui::backend::ClearType::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::backend::ClearType where T: core::marker::Sized
+pub fn ratatui::backend::ClearType::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::backend::ClearType
+pub fn ratatui::backend::ClearType::from(t: T) -> T
+pub fn ratatui::backend::CrosstermBackend<W>::append_lines(&mut self, n: u16) -> std::io::error::Result<()>
+pub fn ratatui::backend::CrosstermBackend<W>::append_lines(&mut self, n: u16) -> std::io::error::Result<()>
+pub fn ratatui::backend::CrosstermBackend<W>::clear_region(&mut self, clear_type: ratatui::backend::ClearType) -> std::io::error::Result<()>
+pub fn ratatui::backend::CrosstermBackend<W>::clear_region(&mut self, clear_type: ratatui::backend::ClearType) -> std::io::error::Result<()>
+impl core::fmt::Display for ratatui::backend::TestBackend
+pub fn ratatui::backend::TestBackend::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl<T> alloc::string::ToString for ratatui::backend::TestBackend where T: core::fmt::Display + core::marker::Sized
+pub fn ratatui::backend::TestBackend::to_string(&self) -> alloc::string::String
+pub fn ratatui::backend::Backend::append_lines(&mut self, n: u16) -> std::io::error::Result<()>
+pub fn ratatui::backend::Backend::clear_region(&mut self, clear_type: ratatui::backend::ClearType) -> core::result::Result<(), std::io::error::Error>
+pub fn ratatui::buffer::Buffer::set_line(&mut self, x: u16, y: u16, line: &ratatui::text::Line<'_>, width: u16) -> (u16, u16)
+impl core::str::traits::FromStr for ratatui::style::Color
+pub type ratatui::style::Color::Err = ratatui::style::ParseColorError
+pub fn ratatui::style::Color::from_str(s: &str) -> core::result::Result<Self, Self::Err>
+pub struct ratatui::style::ParseColorError
+impl core::error::Error for ratatui::style::ParseColorError
+impl core::fmt::Display for ratatui::style::ParseColorError
+pub fn ratatui::style::ParseColorError::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+pub fn ratatui::style::ParseColorError::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl core::fmt::Debug for ratatui::style::ParseColorError
+impl core::marker::Send for ratatui::style::ParseColorError
+impl core::marker::Sync for ratatui::style::ParseColorError
+impl core::marker::Unpin for ratatui::style::ParseColorError
+impl core::panic::unwind_safe::RefUnwindSafe for ratatui::style::ParseColorError
+impl core::panic::unwind_safe::UnwindSafe for ratatui::style::ParseColorError
+impl<E> core::any::Provider for ratatui::style::ParseColorError where E: core::error::Error + core::marker::Sized
+pub fn ratatui::style::ParseColorError::provide<'a>(&'a self, demand: &mut core::any::Demand<'a>)
+impl<T, U> core::convert::Into<U> for ratatui::style::ParseColorError where U: core::convert::From<T>
+pub fn ratatui::style::ParseColorError::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::style::ParseColorError where U: core::convert::Into<T>
+pub type ratatui::style::ParseColorError::Error = core::convert::Infallible
+pub fn ratatui::style::ParseColorError::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::style::ParseColorError where U: core::convert::TryFrom<T>
+pub type ratatui::style::ParseColorError::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::style::ParseColorError::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::string::ToString for ratatui::style::ParseColorError where T: core::fmt::Display + core::marker::Sized
+pub fn ratatui::style::ParseColorError::to_string(&self) -> alloc::string::String
+impl<T> core::any::Any for ratatui::style::ParseColorError where T: 'static + core::marker::Sized
+pub fn ratatui::style::ParseColorError::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::style::ParseColorError where T: core::marker::Sized
+pub fn ratatui::style::ParseColorError::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::style::ParseColorError where T: core::marker::Sized
+pub fn ratatui::style::ParseColorError::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::style::ParseColorError
+pub fn ratatui::style::ParseColorError::from(t: T) -> T
+pub const fn ratatui::style::Style::bg(self, color: ratatui::style::Color) -> ratatui::style::Style
+pub const fn ratatui::style::Style::fg(self, color: ratatui::style::Color) -> ratatui::style::Style
+pub const fn ratatui::style::Style::new() -> ratatui::style::Style
+pub const fn ratatui::style::Style::reset() -> ratatui::style::Style
+pub ratatui::symbols::Marker::Bar
+pub enum ratatui::terminal::Viewport
+pub ratatui::terminal::Viewport::Fixed(ratatui::layout::Rect)
+pub ratatui::terminal::Viewport::Fullscreen
+pub ratatui::terminal::Viewport::Inline(u16)
+impl core::cmp::Eq for ratatui::terminal::Viewport
+impl core::cmp::Eq for ratatui::terminal::Viewport
+impl core::marker::StructuralEq for ratatui::terminal::Viewport
+impl core::marker::StructuralEq for ratatui::terminal::Viewport
+pub fn ratatui::terminal::Terminal<B>::insert_before<F>(&mut self, height: u16, draw_fn: F) -> std::io::error::Result<()> where F: core::ops::function::FnOnce(&mut ratatui::buffer::Buffer)
+pub fn ratatui::terminal::Terminal<B>::insert_before<F>(&mut self, height: u16, draw_fn: F) -> std::io::error::Result<()> where F: core::ops::function::FnOnce(&mut ratatui::buffer::Buffer)
+pub fn ratatui::terminal::Terminal<B>::resize(&mut self, size: ratatui::layout::Rect) -> std::io::error::Result<()>
+pub fn ratatui::terminal::Terminal<B>::resize(&mut self, size: ratatui::layout::Rect) -> std::io::error::Result<()>
+impl core::cmp::Eq for ratatui::terminal::TerminalOptions
+impl core::cmp::Eq for ratatui::terminal::TerminalOptions
+impl core::marker::StructuralEq for ratatui::terminal::TerminalOptions
+impl core::marker::StructuralEq for ratatui::terminal::TerminalOptions
+pub struct ratatui::text::Line<'a>
+pub ratatui::text::Line::alignment: core::option::Option<ratatui::layout::Alignment>
+pub ratatui::text::Line::spans: alloc::vec::Vec<ratatui::text::Span<'a>>
+impl<'a> ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::alignment(self, alignment: ratatui::layout::Alignment) -> Self
+pub fn ratatui::text::Line<'a>::patch_style(&mut self, style: ratatui::style::Style)
+pub fn ratatui::text::Line<'a>::reset_style(&mut self)
+pub fn ratatui::text::Line<'a>::width(&self) -> usize
+impl<'a> core::convert::From<&'a str> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::from(s: &'a str) -> Self
+impl<'a> core::convert::From<alloc::string::String> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::from(s: alloc::string::String) -> Self
+impl<'a> core::convert::From<alloc::vec::Vec<ratatui::text::Span<'a>, alloc::alloc::Global>> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::from(spans: alloc::vec::Vec<ratatui::text::Span<'a>>) -> Self
+impl<'a> core::convert::From<ratatui::text::Line<'a>> for alloc::string::String
+pub fn alloc::string::String::from(line: ratatui::text::Line<'a>) -> alloc::string::String
+impl<'a> core::convert::From<ratatui::text::Line<'a>> for ratatui::text::Text<'a>
+impl<'a> core::convert::From<ratatui::text::Line<'a>> for ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(line: ratatui::text::Line<'a>) -> ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(line: ratatui::text::Line<'a>) -> ratatui::text::Text<'a>
+impl<'a> core::convert::From<ratatui::text::Span<'a>> for ratatui::text::Line<'a>
+impl<'a> core::convert::From<ratatui::text::Span<'a>> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::from(span: ratatui::text::Span<'a>) -> Self
+pub fn ratatui::text::Line<'a>::from(span: ratatui::text::Span<'a>) -> Self
+impl<'a> core::convert::From<ratatui::text::Spans<'a>> for ratatui::text::Line<'a>
+impl<'a> core::convert::From<ratatui::text::Spans<'a>> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::from(value: ratatui::text::Spans<'a>) -> Self
+pub fn ratatui::text::Line<'a>::from(value: ratatui::text::Spans<'a>) -> Self
+impl<'a> core::clone::Clone for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::clone(&self) -> ratatui::text::Line<'a>
+impl<'a> core::cmp::Eq for ratatui::text::Line<'a>
+impl<'a> core::cmp::PartialEq<ratatui::text::Line<'a>> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::eq(&self, other: &ratatui::text::Line<'a>) -> bool
+impl<'a> core::default::Default for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::default() -> ratatui::text::Line<'a>
+impl<'a> core::fmt::Debug for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl<'a> core::marker::StructuralEq for ratatui::text::Line<'a>
+impl<'a> core::marker::StructuralPartialEq for ratatui::text::Line<'a>
+impl<'a> core::marker::Send for ratatui::text::Line<'a>
+impl<'a> core::marker::Sync for ratatui::text::Line<'a>
+impl<'a> core::marker::Unpin for ratatui::text::Line<'a>
+impl<'a> core::panic::unwind_safe::RefUnwindSafe for ratatui::text::Line<'a>
+impl<'a> core::panic::unwind_safe::UnwindSafe for ratatui::text::Line<'a>
+impl<T, U> core::convert::Into<U> for ratatui::text::Line<'a> where U: core::convert::From<T>
+pub fn ratatui::text::Line<'a>::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::text::Line<'a> where U: core::convert::Into<T>
+pub type ratatui::text::Line<'a>::Error = core::convert::Infallible
+pub fn ratatui::text::Line<'a>::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::text::Line<'a> where U: core::convert::TryFrom<T>
+pub type ratatui::text::Line<'a>::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::text::Line<'a>::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::borrow::ToOwned for ratatui::text::Line<'a> where T: core::clone::Clone
+pub type ratatui::text::Line<'a>::Owned = T
+pub fn ratatui::text::Line<'a>::clone_into(&self, target: &mut T)
+pub fn ratatui::text::Line<'a>::to_owned(&self) -> T
+impl<T> core::any::Any for ratatui::text::Line<'a> where T: 'static + core::marker::Sized
+pub fn ratatui::text::Line<'a>::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::text::Line<'a> where T: core::marker::Sized
+pub fn ratatui::text::Line<'a>::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::text::Line<'a> where T: core::marker::Sized
+pub fn ratatui::text::Line<'a>::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::text::Line<'a>
+pub fn ratatui::text::Line<'a>::from(t: T) -> T
+pub struct ratatui::text::Masked<'a>
+impl<'a> ratatui::text::Masked<'a>
+pub fn ratatui::text::Masked<'a>::mask_char(&self) -> char
+pub fn ratatui::text::Masked<'a>::new(s: impl core::convert::Into<alloc::borrow::Cow<'a, str>>, mask_char: char) -> Self
+pub fn ratatui::text::Masked<'a>::value(&self) -> alloc::borrow::Cow<'a, str>
+impl core::fmt::Debug for ratatui::text::Masked<'_>
+pub fn ratatui::text::Masked<'_>::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+pub fn ratatui::text::Masked<'_>::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl core::fmt::Display for ratatui::text::Masked<'_>
+impl<'a> core::convert::From<&'a ratatui::text::Masked<'_>> for ratatui::text::Text<'a>
+impl<'a> core::convert::From<&'a ratatui::text::Masked<'_>> for ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(masked: &'a ratatui::text::Masked<'_>) -> ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(masked: &'a ratatui::text::Masked<'_>) -> ratatui::text::Text<'a>
+impl<'a> core::convert::From<&'a ratatui::text::Masked<'a>> for alloc::borrow::Cow<'a, str>
+pub fn alloc::borrow::Cow<'a, str>::from(masked: &'a ratatui::text::Masked<'_>) -> alloc::borrow::Cow<'a, str>
+impl<'a> core::convert::From<ratatui::text::Masked<'a>> for alloc::borrow::Cow<'a, str>
+pub fn alloc::borrow::Cow<'a, str>::from(masked: ratatui::text::Masked<'a>) -> alloc::borrow::Cow<'a, str>
+impl<'a> core::convert::From<ratatui::text::Masked<'a>> for ratatui::text::Text<'a>
+impl<'a> core::convert::From<ratatui::text::Masked<'a>> for ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(masked: ratatui::text::Masked<'a>) -> ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(masked: ratatui::text::Masked<'a>) -> ratatui::text::Text<'a>
+impl<'a> core::clone::Clone for ratatui::text::Masked<'a>
+pub fn ratatui::text::Masked<'a>::clone(&self) -> ratatui::text::Masked<'a>
+impl<'a> core::marker::Send for ratatui::text::Masked<'a>
+impl<'a> core::marker::Sync for ratatui::text::Masked<'a>
+impl<'a> core::marker::Unpin for ratatui::text::Masked<'a>
+impl<'a> core::panic::unwind_safe::RefUnwindSafe for ratatui::text::Masked<'a>
+impl<'a> core::panic::unwind_safe::UnwindSafe for ratatui::text::Masked<'a>
+impl<T, U> core::convert::Into<U> for ratatui::text::Masked<'a> where U: core::convert::From<T>
+pub fn ratatui::text::Masked<'a>::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::text::Masked<'a> where U: core::convert::Into<T>
+pub type ratatui::text::Masked<'a>::Error = core::convert::Infallible
+pub fn ratatui::text::Masked<'a>::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::text::Masked<'a> where U: core::convert::TryFrom<T>
+pub type ratatui::text::Masked<'a>::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::text::Masked<'a>::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::borrow::ToOwned for ratatui::text::Masked<'a> where T: core::clone::Clone
+pub type ratatui::text::Masked<'a>::Owned = T
+pub fn ratatui::text::Masked<'a>::clone_into(&self, target: &mut T)
+pub fn ratatui::text::Masked<'a>::to_owned(&self) -> T
+impl<T> alloc::string::ToString for ratatui::text::Masked<'a> where T: core::fmt::Display + core::marker::Sized
+pub fn ratatui::text::Masked<'a>::to_string(&self) -> alloc::string::String
+impl<T> core::any::Any for ratatui::text::Masked<'a> where T: 'static + core::marker::Sized
+pub fn ratatui::text::Masked<'a>::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::text::Masked<'a> where T: core::marker::Sized
+pub fn ratatui::text::Masked<'a>::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::text::Masked<'a> where T: core::marker::Sized
+pub fn ratatui::text::Masked<'a>::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::text::Masked<'a>
+pub fn ratatui::text::Masked<'a>::from(t: T) -> T
+pub fn ratatui::text::Span<'a>::patch_style(&mut self, style: ratatui::style::Style)
+pub fn ratatui::text::Span<'a>::reset_style(&mut self)
+pub fn ratatui::text::Spans<'a>::alignment(self, alignment: ratatui::layout::Alignment) -> ratatui::text::Line<'a>
+pub fn ratatui::text::Spans<'a>::patch_style(&mut self, style: ratatui::style::Style)
+pub fn ratatui::text::Spans<'a>::reset_style(&mut self)
+pub fn ratatui::text::Text<'a>::reset_style(&mut self)
+impl<'a, T> core::iter::traits::collect::Extend<T> for ratatui::text::Text<'a> where T: core::convert::Into<ratatui::text::Line<'a>>
+pub fn ratatui::text::Text<'a>::extend<I: core::iter::traits::collect::IntoIterator<Item = T>>(&mut self, iter: I)
+impl<'a> core::convert::From<alloc::vec::Vec<ratatui::text::Line<'a>, alloc::alloc::Global>> for ratatui::text::Text<'a>
+pub fn ratatui::text::Text<'a>::from(lines: alloc::vec::Vec<ratatui::text::Line<'a>>) -> ratatui::text::Text<'a>
+pub struct ratatui::widgets::canvas::Circle
+pub ratatui::widgets::canvas::Circle::color: ratatui::style::Color
+pub ratatui::widgets::canvas::Circle::radius: f64
+pub ratatui::widgets::canvas::Circle::x: f64
+pub ratatui::widgets::canvas::Circle::y: f64
+impl ratatui::widgets::canvas::Shape for ratatui::widgets::canvas::Circle
+impl ratatui::widgets::canvas::Shape for ratatui::widgets::canvas::Circle
+pub fn ratatui::widgets::canvas::Circle::draw(&self, painter: &mut ratatui::widgets::canvas::Painter<'_, '_>)
+pub fn ratatui::widgets::canvas::Circle::draw(&self, painter: &mut ratatui::widgets::canvas::Painter<'_, '_>)
+impl core::clone::Clone for ratatui::widgets::canvas::Circle
+pub fn ratatui::widgets::canvas::Circle::clone(&self) -> ratatui::widgets::canvas::Circle
+impl core::fmt::Debug for ratatui::widgets::canvas::Circle
+pub fn ratatui::widgets::canvas::Circle::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl core::marker::Send for ratatui::widgets::canvas::Circle
+impl core::marker::Sync for ratatui::widgets::canvas::Circle
+impl core::marker::Unpin for ratatui::widgets::canvas::Circle
+impl core::panic::unwind_safe::RefUnwindSafe for ratatui::widgets::canvas::Circle
+impl core::panic::unwind_safe::UnwindSafe for ratatui::widgets::canvas::Circle
+impl<T, U> core::convert::Into<U> for ratatui::widgets::canvas::Circle where U: core::convert::From<T>
+pub fn ratatui::widgets::canvas::Circle::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::widgets::canvas::Circle where U: core::convert::Into<T>
+pub type ratatui::widgets::canvas::Circle::Error = core::convert::Infallible
+pub fn ratatui::widgets::canvas::Circle::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::widgets::canvas::Circle where U: core::convert::TryFrom<T>
+pub type ratatui::widgets::canvas::Circle::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::widgets::canvas::Circle::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::borrow::ToOwned for ratatui::widgets::canvas::Circle where T: core::clone::Clone
+pub type ratatui::widgets::canvas::Circle::Owned = T
+pub fn ratatui::widgets::canvas::Circle::clone_into(&self, target: &mut T)
+pub fn ratatui::widgets::canvas::Circle::to_owned(&self) -> T
+impl<T> core::any::Any for ratatui::widgets::canvas::Circle where T: 'static + core::marker::Sized
+pub fn ratatui::widgets::canvas::Circle::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::widgets::canvas::Circle where T: core::marker::Sized
+pub fn ratatui::widgets::canvas::Circle::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::widgets::canvas::Circle where T: core::marker::Sized
+pub fn ratatui::widgets::canvas::Circle::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::widgets::canvas::Circle
+pub fn ratatui::widgets::canvas::Circle::from(t: T) -> T
+pub enum ratatui::widgets::RenderDirection
+pub ratatui::widgets::RenderDirection::LeftToRight
+pub ratatui::widgets::RenderDirection::RightToLeft
+impl core::clone::Clone for ratatui::widgets::RenderDirection
+pub fn ratatui::widgets::RenderDirection::clone(&self) -> ratatui::widgets::RenderDirection
+impl core::fmt::Debug for ratatui::widgets::RenderDirection
+pub fn ratatui::widgets::RenderDirection::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl core::marker::Copy for ratatui::widgets::RenderDirection
+impl core::marker::Send for ratatui::widgets::RenderDirection
+impl core::marker::Sync for ratatui::widgets::RenderDirection
+impl core::marker::Unpin for ratatui::widgets::RenderDirection
+impl core::panic::unwind_safe::RefUnwindSafe for ratatui::widgets::RenderDirection
+impl core::panic::unwind_safe::UnwindSafe for ratatui::widgets::RenderDirection
+impl<T, U> core::convert::Into<U> for ratatui::widgets::RenderDirection where U: core::convert::From<T>
+pub fn ratatui::widgets::RenderDirection::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::widgets::RenderDirection where U: core::convert::Into<T>
+pub type ratatui::widgets::RenderDirection::Error = core::convert::Infallible
+pub fn ratatui::widgets::RenderDirection::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::widgets::RenderDirection where U: core::convert::TryFrom<T>
+pub type ratatui::widgets::RenderDirection::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::widgets::RenderDirection::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::borrow::ToOwned for ratatui::widgets::RenderDirection where T: core::clone::Clone
+pub type ratatui::widgets::RenderDirection::Owned = T
+pub fn ratatui::widgets::RenderDirection::clone_into(&self, target: &mut T)
+pub fn ratatui::widgets::RenderDirection::to_owned(&self) -> T
+impl<T> core::any::Any for ratatui::widgets::RenderDirection where T: 'static + core::marker::Sized
+pub fn ratatui::widgets::RenderDirection::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::widgets::RenderDirection where T: core::marker::Sized
+pub fn ratatui::widgets::RenderDirection::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::widgets::RenderDirection where T: core::marker::Sized
+pub fn ratatui::widgets::RenderDirection::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::widgets::RenderDirection
+pub fn ratatui::widgets::RenderDirection::from(t: T) -> T
+pub fn ratatui::widgets::Block<'a>::padding(self, padding: ratatui::widgets::Padding) -> ratatui::widgets::Block<'a>
+pub fn ratatui::widgets::Block<'a>::title<T>(self, title: T) -> ratatui::widgets::Block<'a> where T: core::convert::Into<ratatui::text::Line<'a>>
+pub fn ratatui::widgets::Block<'a>::title_on_bottom(self) -> ratatui::widgets::Block<'a>
+pub fn ratatui::widgets::List<'a>::is_empty(&self) -> bool
+pub fn ratatui::widgets::List<'a>::len(&self) -> usize
+pub fn ratatui::widgets::ListState::offset(&self) -> usize
+pub fn ratatui::widgets::ListState::offset_mut(&mut self) -> &mut usize
+pub fn ratatui::widgets::ListState::with_offset(self, offset: usize) -> Self
+pub fn ratatui::widgets::ListState::with_selected(self, selected: core::option::Option<usize>) -> Self
+pub struct ratatui::widgets::Padding
+pub ratatui::widgets::Padding::bottom: u16
+pub ratatui::widgets::Padding::left: u16
+pub ratatui::widgets::Padding::right: u16
+pub ratatui::widgets::Padding::top: u16
+impl ratatui::widgets::Padding
+pub fn ratatui::widgets::Padding::horizontal(value: u16) -> Self
+pub fn ratatui::widgets::Padding::new(left: u16, right: u16, top: u16, bottom: u16) -> Self
+pub fn ratatui::widgets::Padding::uniform(value: u16) -> Self
+pub fn ratatui::widgets::Padding::vertical(value: u16) -> Self
+pub fn ratatui::widgets::Padding::zero() -> Self
+impl core::clone::Clone for ratatui::widgets::Padding
+pub fn ratatui::widgets::Padding::clone(&self) -> ratatui::widgets::Padding
+impl core::cmp::Eq for ratatui::widgets::Padding
+impl core::cmp::PartialEq<ratatui::widgets::Padding> for ratatui::widgets::Padding
+pub fn ratatui::widgets::Padding::eq(&self, other: &ratatui::widgets::Padding) -> bool
+impl core::fmt::Debug for ratatui::widgets::Padding
+pub fn ratatui::widgets::Padding::fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result
+impl core::hash::Hash for ratatui::widgets::Padding
+pub fn ratatui::widgets::Padding::hash<__H: core::hash::Hasher>(&self, state: &mut __H)
+impl core::marker::StructuralEq for ratatui::widgets::Padding
+impl core::marker::StructuralPartialEq for ratatui::widgets::Padding
+impl core::marker::Send for ratatui::widgets::Padding
+impl core::marker::Sync for ratatui::widgets::Padding
+impl core::marker::Unpin for ratatui::widgets::Padding
+impl core::panic::unwind_safe::RefUnwindSafe for ratatui::widgets::Padding
+impl core::panic::unwind_safe::UnwindSafe for ratatui::widgets::Padding
+impl<T, U> core::convert::Into<U> for ratatui::widgets::Padding where U: core::convert::From<T>
+pub fn ratatui::widgets::Padding::into(self) -> U
+impl<T, U> core::convert::TryFrom<U> for ratatui::widgets::Padding where U: core::convert::Into<T>
+pub type ratatui::widgets::Padding::Error = core::convert::Infallible
+pub fn ratatui::widgets::Padding::try_from(value: U) -> core::result::Result<T, <T as core::convert::TryFrom<U>>::Error>
+impl<T, U> core::convert::TryInto<U> for ratatui::widgets::Padding where U: core::convert::TryFrom<T>
+pub type ratatui::widgets::Padding::Error = <U as core::convert::TryFrom<T>>::Error
+pub fn ratatui::widgets::Padding::try_into(self) -> core::result::Result<U, <U as core::convert::TryFrom<T>>::Error>
+impl<T> alloc::borrow::ToOwned for ratatui::widgets::Padding where T: core::clone::Clone
+pub type ratatui::widgets::Padding::Owned = T
+pub fn ratatui::widgets::Padding::clone_into(&self, target: &mut T)
+pub fn ratatui::widgets::Padding::to_owned(&self) -> T
+impl<T> core::any::Any for ratatui::widgets::Padding where T: 'static + core::marker::Sized
+pub fn ratatui::widgets::Padding::type_id(&self) -> core::any::TypeId
+impl<T> core::borrow::Borrow<T> for ratatui::widgets::Padding where T: core::marker::Sized
+pub fn ratatui::widgets::Padding::borrow(&self) -> &T
+impl<T> core::borrow::BorrowMut<T> for ratatui::widgets::Padding where T: core::marker::Sized
+pub fn ratatui::widgets::Padding::borrow_mut(&mut self) -> &mut T
+impl<T> core::convert::From<T> for ratatui::widgets::Padding
+pub fn ratatui::widgets::Padding::from(t: T) -> T
+pub fn ratatui::widgets::Sparkline<'a>::direction(self, direction: ratatui::widgets::RenderDirection) -> ratatui::widgets::Sparkline<'a>
+pub fn ratatui::widgets::TableState::offset_mut(&mut self) -> &mut usize
+pub fn ratatui::widgets::TableState::with_offset(self, offset: usize) -> Self
+pub fn ratatui::widgets::TableState::with_selected(self, selected: core::option::Option<usize>) -> Self
+pub macro ratatui::assert_buffer_eq!
+pub enum ratatui::Viewport
+pub ratatui::Viewport::Fixed(ratatui::layout::Rect)
+pub ratatui::Viewport::Fullscreen
+pub ratatui::Viewport::Inline(u16)
```
</details>

## TODO - Add backwards compatibility notes here
