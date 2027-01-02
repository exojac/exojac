---
description: Borrowing with & and &mut (shared and mutable borrows, how long a borrow lives, field splitting, reference loops, views) and places that own what they hold (owned fields and containers, take and swap).
keywords: &, &mut, borrow, borrowing, shared borrow, mutable borrow, reference loop, view, take, swap, owned field
---
# Borrows and owned places

A borrow lends a value without giving it up: `&x` lends it shared, to read,
and `&mut x` lends it mutably, to change. The owner keeps the value, and the
checker proves that no borrow outlives it. A field or a container may be the
owner of what it holds. See [Ownership](ownership.md) for the states and for
moves.

## Borrows

- **A borrow lives while it is used.** An owner may be moved once its
  borrows have ended, and is kept alive while a borrow of it lives. An
  `own` view (one that owns what ends by running code, below) uses what it
  borrows where its block ends.
- **A borrow cannot outlive its owner** (E1304). A later use requires the
  owner to remain in scope and any transfer of ownership to preserve the
  borrowed object. A value that
  carries a borrow borrows as the borrow does: the result of a call that
  returns a borrow, a view (below), a container a borrow is put in, a
  closure that captures one, an iterator made from one. A tuple with a `&` among its items borrows
  too: `def pick(b: &Buffer) -> tuple[&Buffer, int]` lends its result
  what it was lent, and each item unpacked from it that the annotation
  marks `&` borrows (`(k, n) = pick(&a)`, then `finish(a)` while `k` is
  used later is E1304).
- **A borrow local holds the object it refers to for as long as it lives.** A value no place
  holds, such as what a property's getter makes (a C++ class's field read through its getter is
  a new handle of the field each time), is kept by the borrow, not dropped at the end of its
  statement: `r: &Position = c.made;` holds the `Position` the getter made, and
  `r: &std_vector[i32] = shelf.items;` the handle of the C++ field. The borrow's loans are
  judged as any borrow's.
- **`del` of an owner ends it as a move does.** While a borrow of it is
  held (by a local, a closure that captures it, a struct or a view made from
  it, a task it was lent to), `del p` is E1304, and reading `p` after it is
  E1301 until it is assigned again. Taking an owner with `take(w.p)` or
  `take(x)` while it or its container is borrowed is E1304 too, except for
  the transfer into a fresh list described below. Clearing an optional
  owned field with `w.p = None`, or [deleting](fields.md#deleting-a-field)
  one with `del self.p`, drops its old value at that statement. A live
  shared borrow of the field prevents the assignment (E1303) and the
  `del` (E1321).
- **A direct borrow can follow a managed object into a fresh local list.**
  Given `item: own Job | None` and `view: &Job | None = &item` (or a
  mutable borrow), the statement `jobs.append(take(item))` transfers
  ownership to `jobs`. The list must come from a local list literal with
  no earlier aliases or escapes. Until the last use of `view`, access
  the object through that view. Growing the list with `append` or
  `reserve` preserves the separately allocated object. A borrow of a
  list slot such as `&jobs[0]` still prevents growth. Removing or
  replacing an item, clearing the list and passing it to another
  consumer all require the view's last use to have passed.

  A helper may perform the transfer. For example, this function takes
  the owner and appends it to its caller's list.

  ```jac
  def enqueue(jobs: &mut list[own Job | None], item: own Job | None) {
      jobs.append(take(item));
  }
  ```

  The compiler follows the transfer through functions that directly
  forward those arguments, including across modules. Before or after
  that call, a helper may reserve a literal capacity on the destination
  or append `None`. A helper can branch on a Boolean parameter if
  every normal return transfers the same owner to the same list.
  For example, it can raise an exception on failure and call `enqueue`
  on success. A plain `return;` before the transfer breaks this
  guarantee, even inside a `do` block computing the exception.
  A helper that may discard the owner, clear the destination or let
  the list escape has no such guarantee.
  If the caller makes the append conditional, both `item` and `jobs`
  must remain valid after the branches join. A transfer whose failure
  can resume inside the function is refused.
  Each assignment to the view must borrow directly from a local owner.
  A view that also borrows a managed temporary or an unowned local cannot
  follow the move.

  A method can also use `self.jobs.append(take(item))` when the class
  declares `has jobs: own list[own Job | None] = [];`. The method may
  call another method that appends the owner to that field. It can also
  grow the field with `self.jobs.reserve(8);` or acquire a separate
  `own std_mutex` field with `std_lock_guard[std_mutex].make_std_mutex`.
  A borrow of the job survives the end of that guard's scope because
  the list keeps the job alive. The compiler checks each statement in
  that scope. A helper that clears the list while holding the mutex
  still invalidates the borrow. The compiler checks the caller too.
  Construct the receiver in an `own` local with the default constructor,
  give no arguments and call the method directly before sharing or
  otherwise using that local. This keeps another reference from clearing
  the field while the view is live. A bound method value cannot carry
  this requirement.

  A private C++ vector of unique pointers can stay native. Before a
  function returns a stored object's `label.c_str()`, the compiler
  checks every append and lookup in the module. A fresh
  `std::make_unique` result can go straight into the vector or move
  there from a local owner. With an implicit default constructor the
  caller can set the string before the move. The compiler checks the
  defaults of the other fields too. Empty standard vectors and unique
  pointers with their usual allocator or deleter, mutexes and standard
  strings can sit beside the label. For nested objects, the compiler
  checks each default initializer and follows direct constructor and
  helper calls to make sure they do not publish a pointer to the object
  or one of its fields.

  A private helper can assign the string and return an owned result,
  such as an error message, to a local.
  The caller and helper may also initialize a separate field when the
  compiler can prove that access leaves the string alone.

  A later lookup may update a separate field such as `seen`. The
  compiler checks which fields a method or a helper taking a mutable
  reference touches. A module-private pointer initially set to null
  can remember a lookup result when all its uses test for null or
  operate only on those separate fields. Copying that pointer into
  another global prevents the loan.

  An internal C++ class can hold that reference in a private field.
  For example, a factory can forward a packet to a viewer whose methods
  update only its counter. Clang must establish that the factory hands
  its argument straight to the constructor. The compiler checks that
  the constructor uses it only for that field, then checks every use
  of the field. A factory that also saves the argument elsewhere cannot
  provide this guarantee. Dynamic attribute lookup hides private
  and protected native fields and their generated accessors.

  Publishing the object during construction, saving another pointer
  before the move, clearing the vector or resetting a stored pointer
  prevents the proof. So does a second lookup that
  could change the string (E1306).

  A final [owned LLVM thread pool](../interop/c-modules.md) can also take
  a worker that reads the view. The pool joins at scope exit before the
  list releases its items. Submitting the task ends the caller's access
  to the receiver.
- **A borrow counts from where it is made.** What a local holds at a use
  is what the bindings that reach that use lent: a local bound to one
  borrow before a loop and to another after it holds the first in the first
  loop and the second in the second, so a change to the owner between
  them is no conflict. Where paths join, it holds what either lent: after
  an `if` whose branches each bind `r`, `r` borrows both owners, and a
  binding late in a loop's body is what a use earlier in the next turn
  holds.
- **A consuming method requires ownership.** Calling a method declared
  with `self: own Self` or `self: lin Self` through a shared or mutable
  borrow is E1306. Call it on the owner after the last use of the borrow.
- **A borrow of a local is not returned** (E1306), an `own` value's, a
  struct's (`return &mut p;` of a struct local `p`) or a parameter's taken by
  value (`p: own Buffer`, a struct `p: Spot`). A function may return a borrow
  it was lent: `def lend_back(b: &Buffer) -> &Buffer`.
  When a function returns a struct by borrow, each possible result must
  lend a place that survives the call. This includes both branches of a
  conditional, the final expression of a `do` block and a value carried by
  `break` to that block. A shared borrow can only lend a shared result.
  Writing through an `&mut` result changes the original struct.
  A shared loan can also select a struct at a fixed tuple position.
  For example, `def second(row: &tuple[int, Spot]) -> &Spot { return &row[1]; }`
  lends the stored item. Replacing or deleting the tuple while the
  result is live gives E1303 or E1304. Tuple items cannot be lent mutably.
- **A result that borrows from an argument is as long-lived as what was
  lent.** `return lend_back(&p)` of an `own` local `p` returns a borrow of
  `p`, and is E1306 as `return &p` is; so is a chain of such calls
  (`lend_back(lend_back(&p))`), a method whose receiver is lent
  (`return d.get()` with `def get(self: &mut Den) -> &mut Bag`), and the
  result held in a local first. A function lent `x` may return
  `lend_back(x)` or `x.get()`: what it lends on, it was lent. Which
  arguments lend a call's result is a fact of the function called: for
  one with a Jac body, its receiver and every parameter whose mode is `&`
  or `&mut` or whose type carries a borrow; for one a
  [Rust crate](../interop/rust-modules.md) gives, the inputs whose
  lifetimes the result's are, as rustc resolved the signature
  (`get(&self, k: &Did) -> Option<&V>` by the receiver alone,
  `out_of<'a>(&self, of: &'a Table<V>, k: &Did) -> Option<&'a V>` by `of`
  alone).
- **A borrow starts at a local, a parameter, `self` or another borrow, or at
  a value made in place, for as long as the statement that makes it.** See
  [A borrow of a value made in place](#a-borrow-of-a-value-made-in-place). A
  module's `glob` that can change is lent for one statement too. A borrow kept
  past the statement is E1323. A `comptime` constant, and a `glob:priv` that its
  module only reads, last as long as the program (see
  [A borrow of a global](#a-borrow-of-a-global)). The
  local a borrow starts at is under the borrow's loan while the borrow is used: a
  managed local (`b = Buf(n=1); r: &Buf = &b;`) is not assigned or grown
  while `r` lives (E1303, and E1302 under a `&mut` borrow), nor deleted
  (E1304), and `r` is not returned, kept in a global or a container that
  outlives it, or captured by a closure that does (E1306). A struct in a
  local is the frame's own, so a borrow of it is judged as one of an `own`
  value is: changing the local while a mutable borrow of it is live is
  E1302, keeping the borrow past the local's block E1304, and returning it
  E1306.
- **What a container holds in place is the container's.** Writing an item
  of a list or a dictionary, or a field of a struct it holds, writes the
  container: `seats[0] = Seat("a")` and `seats[0].row = 1` are E1303 while
  `&seats`, `&seats[0]`, or a borrow a call made from either is used. A
  field of another struct in it is not (`&seats[0].left` and
  `seats[0].right.row = 1`). An object the list holds is shared, not held in
  place, so `buffers[0].n = 1` writes the object and is accepted.
- **One mutable borrow at a time** (E1302), and no change through the owner
  while a shared borrow is live (E1303). **While a `&mut` borrow lives, what
  it lends is reached through it alone**: reading the owner, lending it by
  `&`, giving it as a `self: &` receiver or to a `&` parameter meanwhile is
  E1302, whether the borrow is written out (`r = &mut t; n = t.total();
  r.a.n = 1`), a method's `&mut` result, a loan of its whole receiver
  (with `def slot(self: &mut Tray, k: int) -> &mut Slot`, `s = t.slot(0);
  n = t.a.n; s.bump(1)`), a view a method of a `&mut` receiver lends whose
  Rust type holds a `&mut` (`v = q.front_mut()`), or a value whose type holds
  a `&mut` (a struct with a `&mut` field, at any depth: `l = Lens(b=&mut p);
  n = p.x; l.b.x += 1.0`). A struct that holds only `&` borrows is no `&mut`
  borrow, though it is given by value: with `obj Cursor { has src: &str; }`,
  `s = Span(start=e, end=d); print(e.peek(), s.start.pos)` passes. A field
  that was not lent stays free (`s = &mut t.left; n = t.right.n;`), and what
  the call that makes the borrow reads of the owner is read before it
  (`s = t.slot(t.k)`). A borrow's last use is its holder's last use; the
  holder's scope end counts as one only where its end can reach the borrow:
  where the holder's own type has an end of its own (a `__del__`) or owns a
  part that holds the `&mut` and has one. That one answer holds for every use of the owner: a read, a write
  and a second `&mut` after the holder's last use pass alike. `v: own Lending =
  Lending(tag=Tag(n=1), buf=&mut b); v.buf.n += 1; print(b.n); b.n = 5;
  m = &mut b; m.n += 1` passes: `Tag`'s `__del__` runs where `v`'s scope ends
  and does not reach `b`. With
  `obj Pen { has at: &mut Buffer; def __del__ { self.at.n += 1; } }`, after
  `w: own Pen = Pen(at=&mut b); w.at.n = 2;` each of `return b.n`, `b.n = 3`
  and `m = &mut b` is E1302: `w`'s end writes through the borrow after it. A `&mut x` argument and a call of a
  method whose receiver is `self: &mut` lend `x` mutably for the call, so
  `r = &a; bump(&mut a); print(r.n)` is E1302. A borrow a call returns
  counts as one written out: with `def lent(self: &Counter) -> &Counter`,
  `r = c.lent(); c.poke(); print(r.n)` is E1302 where `poke` takes
  `self: &mut Counter`, though no `&` is written. `exojac check` judges
  what a call or an index returns as `exojac build` does. A loan made
  through a borrow a local holds is a reborrow of what that borrow lends,
  not a second loan of its owner, and does not conflict with the borrow's
  own: a range `for` over a C++ container whose `begin()` lends begins its
  two iterators through its `&mut` range, and both live.
- **What one of two borrows lends on is apart from the other.** After
  `(a, b) = state.split_at(2)`, which lends two parts of `state` side by side,
  `(c, d) = b.split_at(1)` and `c = &mut b[1:]` pass while `a` is in use. What
  was lent through `b` conflicts with `b` and with `state`: `b[0] = 5` while `d`
  is in use is E1302, and so is `state.split_at(1)` while `a` is.
- **A second name of a borrowed object is the same borrow.** After `b = a` of an
  `a` that is a `&mut list[int]`, or `b = view.rows` of such a field, either name
  may be used. What one of them lends is lent by both: with `c = first(b)`,
  using `a` or `view.rows` while `c` is in use is E1302, as using `b` is. Once
  either name is bound to something else they are apart. `b = a` of a borrowed
  struct is a copy, and what it lends is its own. The names of `a = b = first(xs)`
  are second names of each other, and `a = b = &mut point` of a struct, which
  would lend one place twice, is E1302.
- **A view's exclusive borrows are separate from each other.** Where one struct or
  tuple holds several `&mut`, each may be lent on while another is live: with
  `struct Halves { has left: &mut Count, right: &mut Count; }`,
  `h = whole.halves(); a: &mut Count = h.left; b: &mut Count = h.right;
  add_both(a, b)` passes, as it does for two items of a tuple of such structs
  read by constant indexes (`pair[0].at`, `pair[1].at`). The method that made
  the view already proved that the two do not overlap. Lending `h.left` twice is
  E1302, and so are two fields that hold objects (`h.x.at` and `h.y.at`, where `x`
  and `y` are of an `obj` class), which may be one object.
- **A copy of what holds an exclusive borrow is a second one.** With
  `struct Nest { has bird: &mut Bird; }`, each of `list(nests)`, `nests[:]`,
  `nests + nests`, `nests.copy()`, `sorted(nests, key=rank)`, a comprehension
  that gives the items on and `nests.append(nests[0])` reads one `&mut` into two
  places, and using both is E1302. `nests * 2` is E1302 as it stands.
  `more = nests` is the same list, and `nests.pop()` takes the item out of it.
- A method may update its receiver and return an exclusive view of a field.
  The returned loan starts after the update. Packing the view in an enum and
  extracting it in a pattern continues the same loan. While the extracted view
  is in use, the original owner and intermediate views are still off limits.
- Evaluation order matters at the last use. Suppose `view.item` exclusively
  borrows `data`. If the last use of `view` is in the left operand of
  `view.item.n == 0 and data.n == 0`, the right operand can read `data`.
  Reversing the operands is E1302 because the view can still be used after
  the read. The two arms of a conditional expression are mutually exclusive.
- **The loans one call's arguments make are held together for the call**,
  and conflict as any two loans do: `both(&a, &mut a)`, two `&mut a`, or a
  closure that captures `a` beside `&mut a` (or one that writes `a` beside
  `&a`) is E1302, whether the closure is written there or held in a local
  first (`bump = lambda { a.n += 1; }; run_beside(bump, &a)`), and so is a
  struct with a borrow field held in a local; the receiver is one of the loans, so `a.merge(&mut a)` is
  E1302 and a method that writes its object called as `a.copy_from(&a)` is
  E1303; an owner given to an `own` parameter after a loan of it in the same
  call (`take(&a, a)`) is E1304. Loans of different fields
  (`f(&mut t.left, &t.right)`) do not conflict. Neither do loans of different
  fields of a container's items (`f(&mut rows[i].left, &mut rows[j].right)`),
  whichever items `i` and `j` name, where each field holds a value. Loans of
  one field of two items (`rows[0].left` and `rows[1].left`) are E1302.
  A loan that an argument's own call takes ends when that call returns, unless
  its result carries the loan: `add_to(halve(&mut a), &mut a)` is accepted where
  `halve` returns a number, and is E1302 where it returns a borrow of `a`.
  What a call lends to a `&mut T` parameter is reserved while the remaining
  arguments run, and lent exclusively when the call begins. Reading it in a later
  argument is accepted, whether the argument is a local, a field or an item, and
  whether it is written `s` or `&mut s`:

  ```jac
  struct Tally {
      has n: int = 2,
          items: list[int] = [5];
  }

  struct Board {
      has first: Tally = Tally();
  }

  def set_value(tally: &mut Tally, n: int) {
      tally.n = n;
  }

  with entry {
      board = Board();
      set_value(&mut board.first, board.first.n + board.first.items[0]);
      print(board.first.n);
  }
  ```

  ```output
  7
  ```

  A later argument cannot change or move what is reserved, or keep another borrow
  of it into the call: `set_value(&mut s, s.change())` is E1302 when `change` takes
  a mutable receiver. So is `read_after(&a, a.change())`, beside a shared borrow.
  In `read_after(n=a.change(), r=&a)` the change finishes before the borrow
  begins. Keyword arguments run in source order.
  A span is lent the same way: in `fill(&mut xs[:], len(xs))` and, where `part` is a
  `&mut span[T]`, `fill(part, len(part))`, the later argument reads.
  A later argument that may change it by another name is E1322:
  `mark(&mut a.stubs[0], b.empty())` is refused when `empty` clears `stubs`, for `a` and
  `b` may be one object, and `mark` would then write to an item the list has let go.
  So is `size(a.first(), b.empty())` where `first` returns a borrow of the struct
  `a.stubs[0]`: only what an argument reads from a place itself is held for the call.
  A borrow returned by a call on the way to a method's receiver is
  already live when its arguments run. If `p.inner_mut()` lends
  `&mut p.inner`, then `p.inner_mut().set_value(p.inner.n)` conflicts
  with that loan. Reading a disjoint field like `p.other.n` is allowed
  when the method lends only `inner`. A direct call on an owned field
  can read it to compute the argument (`p.inner.set_value(p.inner.n + 1)`).
  The argument cannot replace that field or move its owner.
- **What is lent for a call is alive for the call.** Where what a call is
  lent, `f(&home.tag)`, `f(&xs[0])`, `f(&shown)` or a method's receiver, is
  read from a place the callee may assign another way (a field or an item of
  an object it can reach, a module's `glob`), the caller holds the value
  until its statement ends: the callee may assign the field, clear the list or
  assign the global, and still reads what it was lent, which ends after the
  call.
- **A shared borrow only reads.** Through `&x`, a `self: &T` receiver or
  the element a shared `flow for` lends, assigning a field is E1320 and
  calling a method that changes the object is E1318. A method called on
  an object may be any class's override of it, so what it may do to the
  object is what its declaration says: one whose receiver is written
  `self: &T` only reads it, and its body is held to that; one that does
  not say so may change it, and calling it is E1349. A method of a struct, and one called through
  its class (`Counter.get(c)`), is the one method, and is judged by its
  body: it changes its object when it assigns the object's fields, changes
  a builtin container the object holds (`append`, `pop`, `clear`, ...), or
  calls a method that does. On a frozen object, writing anything the
  object reaches counts as well (see `exojac docs ownership`, "lin and imm").
  What a name is bound to is still what was lent: with `r: &Gadget`, a
  write through `g = r`, `x: any = r`, `(r as Gadget)` or
  `case Gadget() as g` is E1320 or E1318 as one through `r` is. So is one by a
  tuple target
  (`(r.n, k) = (1, 2)`), by `+=` on a container or on an object whose
  `__iadd__` changes it, and one inside a closure that captures `r`. A
  closure that writes through a captured local which may hold what `r` lends
  is E1303 where it is made. A method called through an `any` is judged by
  every method of that name in the program, and by the builtin containers'
  (`append`, `update`, ...). A managed object that a field or an item holds
  is a value of its own when a local takes it: `r.dial.level = 9` is E1320,
  and `d = r.dial; d.level = 9` changes the dial, which others may hold.
- **What a closure writes of the locals it captured is written where the
  closure runs.** That is an assignment to the local or to a part of it, a
  method that changes it, `&mut` and a move, in the closure's own body or in a
  closure that one calls. A call may run the closure it calls, one it is given for
  a parameter the function calls, one an object given to it keeps, and, where the
  compiler cannot say what the call runs, one kept in a global. A call that is given a
  closure, or an object that has one, may keep it there where the function puts it in a
  global. A value whose type can hold no closure keeps none, and neither does a crate's
  function that only walks the iterator it is given. While `held = &meter` is
  still used, such a call is E1303, and `read(&meter, change)`, where `change`
  writes `meter`, is E1302. Between the borrows a closure writes what it likes,
  whether it is called by name or kept in an object. A call
  holds the object, list or dict it is given, so a closure given to it may replace the local that
  named the object, and may call the methods of an object that change it.
  A generator runs where its items are drawn, not where it is made. After
  `made = (add(k) for k in ks)`, `made = map(add, ks)` or `made = count()` of a nested
  `def count -> Iterator[int]`, a borrow of what `add` writes is E1303 at the `next(made)`,
  the loop or the `list(made)` it is used after. A generator that yields closures counts as
  running them.

  ```jac
  # expect: E1302, E1303
  struct Meter {
      has n: int = 0;
  }

  def read(meter: &Meter, change: Callable[[], None]) -> int {
      change();
      return meter.n;
  }

  with entry {
      meter = Meter();
      def change {
          meter = Meter(n=meter.n + 1);
      }
      change();
      print(meter.n);
      print(read(&meter, change));
      held = &meter;
      change();
      print(held.n);
  }
  ```
  A closure lends a local it captured as a function lends its own. Inside
  the closure, `held = &meter; meter = Meter()` is E1303 while `held` is used,
  `swap(&mut twin.left, &mut twin.left)` is E1302, and `twin.left` may be
  lent while `twin.right` is written, `self.twin` the same.
  A closure it captured, or was given by the function that made both, writes
  there too: with `def renew { meter = Meter(); }` beside it, `held = &meter; renew()`
  is E1303 while `held` is used.
  What a closure reads of the locals it captured is read where it runs, too. While
  `held: &mut Meter = &mut meter` is still used, a call that runs a closure that reads
  `meter` is E1302, and so is `change(&mut meter, show)` where `show` reads it. An object
  the call itself is lent may be read there, as its methods may be called.
- **What a borrow reads through stays put.** While `cur = &head.next` is
  live, writing the field `next` is E1321: on `head`, on an
  alias of it, or on any other object of the class that declares the field or
  of a class under it, which may be `head`.
  A borrow a call gives reads through what the function went through to
  reach it: after `held = first(&values)`, where `first` returns
  `&values[0]` or a struct that holds it, `values[0] = Point(7)` is E1321
  while `held` is used. The borrow begins when the call returns, so what `first`
  itself wrote on the way is no conflict. The same goes for what a closure returns and what a
  generator yields. A call that may write that field is E1322. What a function writes is
  found from its body and the functions it calls. A `Callable` parameter it
  calls writes what the function given for it does: `repeat(3, lambda (i: int)
  -> int { return i; })` writes nothing, and a lambda that assigns the field
  is E1322. That holds too where a lambda in the function calls the parameter.
  A parameter that is a `dyn` of an interface is judged the same way:
  `drained(CountDown(left=4))`, which calls the parameter's `step`, writes what
  `CountDown.step` does. A call of any other `Callable` (one read from a field, or
  one the caller was given itself) may run any function of the program, and so may
  a call of an interface's method, or of a method on an object where the program
  has an override of it. Such a call is E1322 when both of these hold:

  - something in the program assigns the field after its object is made, lends it as
    `&mut`, or sets it with `setattr`;
  - the call can reach an object that has the field.

  An item held in the list itself, which a struct is and which any `&mut xs[i]` lends, moves
  when the list grows or is put in another order. After `d = &xs[0]` a call of `append`,
  `extend`, `insert`, `sort`, `reverse` or `reserve`, a dict's `setdefault`, or `+=` on what may
  be the same list is E1322 while `d` is used. A list made in the function that no other name or
  object holds is not the same list as another, and neither is what a `&mut` parameter lends.
  A call is judged by the list it changes there: `other.fill()`, whose body appends to the `own`
  list of its `self`, moves nothing of another `&mut` parameter, and a function that grows only a
  list it made moves nothing of the caller's. What a function reaches through a global may be
  any object, also the one a `&mut` parameter lends. An
  item that is an object stays where it is, so `d = &people[0]` outlives an `append`.

  A function that adds to one parameter's list while it reads an item of another's is right
  only when the two are apart, so each of its calls has to give it two objects. These are:

  - a list, or an `own` object, made in the caller, beside anything else;
  - an object made in the call itself, beside anything else, unless its class has an `init` or
    a `postinit`, which may have stored it;
  - two objects the caller made and holds by two names. One that is not `own` is not told
    apart from a parameter or a global: declare it `own` to lend it beside one;
  - two `&mut` parameters of the caller, whose own callers are then held to the same;
  - two places that a test before the call tells apart, as below.

  Any other call is E1322:

  ```jac
  # expect: E1322
  struct Tin {
      has n: int = 0;
  }

  obj Tray {
      has tins: own list[Tin] = [Tin(n=1)];
  }

  def refill(tray: &Tray, out: &mut list[Tin]) {
      first = &tray.tins[0];
      out.append(Tin(n=2));
      print(first.n);
  }

  def both(a: Tray, b: Tray) {
      refill(&a, &mut b.tins);
  }

  with entry {
      made: list[Tin] = [];
      refill(&Tray(), &mut made);
      tray = Tray();
      both(tray, tray);
  }
  ```

  **A test of identity tells two places apart.** Two fields may hold one list, so a write to
  one is taken to reach the other. After `assert a is not b;`, after `if a is b { return; }`, and
  in the branch of `if a is not b`, they are two objects, and an item of one may be lent while
  the other grows:

  ```jac
  struct Tin {
      has n: int = 0;
  }

  struct Pan {
      has items: list[Tin] = [];
  }

  struct Shelf {
      has near: Pan,
          far: Pan;
  }

  def restock(shelf: Shelf) {
      assert shelf.near.items is not shelf.far.items;
      first = &shelf.near.items[0];
      shelf.far.items.append(Tin(n=2));
      print(first.n);
  }

  with entry {
      restock(Shelf(near=Pan(items=[Tin(n=1)]), far=Pan()));
  }
  ```

  Without the `assert` the `append` is E1303, and a call that appends there is E1322; the
  error's help gives the test and where to write it. Each place is a local or a parameter, or
  fields read from one (`shelf.near.items`), not an item or a call. A name given one of the
  places, `row = shelf.near.items;`, is told apart as the place is. What a test tells lasts
  until either place, or anything on the way to it (`shelf`, `shelf.near`), may be assigned: by
  a statement, by a call that may write it, or across an `await` or a `yield`. It is about the
  two objects alone: lists held in two lists need a test of their own.

  Such a function cannot be taken as a value (E5090), and an override, a lambda or a
  generator is refused at the `append` itself, since its calls are not all known.

  `for p in &self.pans { self.out.append(p); }` is accepted where `p` is not used after the
  `append`.

  A field nothing writes stays put whatever is called, and so does a field of an object
  the call has no way to:

  ```jac
  obj Limits {
      has most: int = 3;
  }

  obj Matcher {
      has limits: Limits = Limits();
  }

  def tighten(matcher: Matcher) {
      matcher.limits = Limits(most=1);
  }

  def scaled(matcher: &Matcher, scale: Callable[[int], int]) -> int {
      limits: &Limits = &matcher.limits;
      return scale(2) + limits.most;
  }

  with entry {
      matcher = Matcher();
      print(scaled(&matcher, lambda (n: int) -> int { return n * 5; }));
      tighten(matcher);
      print(scaled(&matcher, lambda (n: int) -> int { return n * 5; }));
  }
  ```

  ```output
  13
  11
  ```

  `scale(2)` may run any function given as a `Callable`, but none of them has a `Matcher`.
  Once one does, `scale(2)` is E1322:

  ```jac
  # expect: E1322
  obj Limits {
      has most: int = 3;
  }

  obj Matcher {
      has limits: Limits = Limits();
  }

  def scaled(matcher: &Matcher, scale: Callable[[int], int]) -> int {
      limits: &Limits = &matcher.limits;
      return scale(2) + limits.most;
  }

  def main {
      matcher = Matcher();
      print(
          scaled(
              &matcher,
              lambda (n: int) -> int {
                  matcher.limits = Limits(most=1);
                  return n;
              },
          ),
      );
  }

  with entry {
      main();
  }
  ```

  A call reaches the objects it is given, its receiver among them, and whatever else its
  code can get at: globals and statics, what a closure captures or keeps in a default,
  the object of a bound method, what a generator, coroutine or task holds, the nodes,
  edges and walkers of the graph, exceptions, and what was given to foreign code or made
  a pointer. From each it reaches what the fields and items hold. This is judged by type
  and over the whole program, even in modules this one does not import: a closure that
  captures some `Matcher` counts as one that captures this one, a base class leads to its
  subclasses, an interface to the classes that conform to it, and `any` or a type
  parameter to every type it is given. A library other programs link against, and a
  program of a `cpython` or JavaScript space, count every object as reached.

  What a generator or a coroutine binds as `own` is not reached this way: only its own code
  gets at the object, and one that is running [cannot be
  resumed](generators.md#sending-values-in). What the object's fields share with others still
  is, and so is the object itself where the generator captures it in a closure, or lends it to
  what it binds, returns or gives to a call that can keep it.

  A struct held in a struct lies in it, and a struct lent as `&mut`, or held by a local no closure
  captures, is this function's alone while it runs. A call has no way to such a struct but what it
  is given, so none is refused for a borrow of a struct inside it:

  ```jac
  struct Lane {
      has marks: list[int] = [];
  }

  struct Lanes {
      has ahead: Lane = Lane(),
          back: Lane = Lane();
  }

  def relay(lanes: &mut Lanes, step: Callable[[int], int]) {
      ahead = &mut lanes.ahead;
      back = &mut lanes.back;
      back.marks.append(step(1));
      ahead.marks.append(step(2));
  }

  with entry {
      lanes = Lanes();
      relay(&mut lanes, lambda (n: int) -> int { return n * 5; });
      print(lanes.ahead.marks, lanes.back.marks);
  }
  ```

  ```output
  [10] [5]
  ```

  A borrow that goes on into what the struct holds, such as `&lanes.back.marks`, reads through
  the list the assignment releases, and is judged as above.

  The same limit holds for a call whose writes are known: one that assigns `limits` only
  on a `Matcher` it made itself leaves the borrow alone. A field `limits` of a class that is
  neither a base nor a subclass of `Matcher` is another field, and assigning it changes
  nothing here. A method
  no class of the program overrides is judged by its body. A builtin method
  that removes items (`pop`) writes them: the items of the container it is
  given, by that container's type. A borrow read through an item of another container
  is written by it only where the two containers' types can be one
  container's (the same type, or either `any` or a union that holds the
  other). The items a generic function or object writes are those of the
  types its call gives it: `store(&mut numbers, 2)` writes a `list[int]`.
  A struct field declared `&T` passes on the original borrow. For
  example, if `view.item` holds a shared reference to a `Link`, a local
  `item: &Link = view.item;` can stay live across a callback. A borrow of
  `item.next` still prevents a call that could replace `next`.
- **A borrow read out of a view borrows what the view does, not the view.**
  With `struct View { has item: &Gauge; }`, `item: &Gauge = view.item;` stays
  live after `view` is assigned another view or taken out of a list
  (`&views.pop().item`). A function passes this on: when each result of
  `def shown(self: &Self) -> &Gauge { return self.view.item; }` is read
  through a field declared `&`, a call lends what the receiver borrows and
  leaves the receiver free. If one result is a borrow of the receiver's own
  storage, the call lends the receiver too. The same holds of each `&`
  parameter, and of a method of an `obj`: an override that lends its receiver
  or a parameter where the method it overrides does not is E1343, so a call is
  judged by the method its receiver's type names. A call of a method an
  interface requires lends what it is given.
- **A result lends only what the function puts into it.** A type that owns a
  closure may carry a borrow, but `def made(self: &Self, step: int) -> own
  Watch { return Watch(lambda (k: int) -> int { return step * k; }); }` puts
  none of its receiver into its result, so a call leaves the receiver free and
  the result may leave the function that made it.
- **A `&` parameter the function never names lends its result.** `static def
  of(base: ptr[T], count: int, owner: &mut V) -> Window[T]` makes its result
  from an address, which no rule follows: `owner` is there to say what the
  address is within, so `owner` stays lent while the window is used. A
  parameter given by value says the same where its type can hold a borrow:
  after `words = tied(made, view)` of a `def tied[S, V](made: S, owner: V) -> S
  { return made; }`, `words` borrows what `view` does, though `tied` returns only
  its first argument. A
  method that overrides another, or that an interface requires, takes its
  parameters from there, so an unread one given by value lends nothing.
- **A borrow can be declared before the branches that give it.** `seen: &Pin;`
  borrows nothing until `seen = &b.low;` runs. A read that some path reaches
  with nothing assigned is E1344. A `match` that covers every member of a sum
  has no path past its cases, so a borrow each case assigns is assigned after
  it.
- **A result of a type parameter's type borrows what that type does.** Where
  `def visited[V: Visitor](v: &mut V) -> Result[int, V.Err]` returns the error
  `v.enter()` gave, a call of it leaves `v` free if the visitor's `Err` is a
  type that borrows nothing, and lends `v` if `Err` borrows.
- A shared borrow can select a struct from an owned union field. For
  example, if `self.item` is declared `own Pin | None`, a method on
  `&Self` returning `&Pin` can return `self.item as Pin`. The cast checks
  the type and lends the stored struct for the lifetime of the borrow.
  Returning the same expression from a local owner or a temporary is
  rejected. A cast used by value still copies the struct.
- **Borrows split by field**: while `&p.name` is held, `p.score` may be
  written, or lent to a call: `v = &mut p.items; bump(&mut p.score); v.append(1)`.
  A method's receiver splits as an argument does where the field is a struct
  held in place: with `reader = pair.full.reader();` in use,
  `pair.spare.put(row)` is accepted. The fields of a `union` share their bytes,
  so lending the second is E1302.
  Longer places split in the same way while the owner alone holds what they
  go through: `both(&mut p.one.half, &mut p.two.half)` is accepted where `one`
  and `two` are structs or `own` fields. Where they are fields of an `obj`
  type, both may hold one object, so the two places may be one, and the call
  is E1302. `&mut p.one.half` beside `&mut p.two.spare` is accepted, as those
  are two places of one object too.
- **The same place of two objects may be one place.** Two parameters may be
  given one object, so `both(&mut a.half, &mut b.half)` is E1302 where `a` and
  `b` are of one `obj` type or of a type and one under it, and so is one of
  them bound to a name while the other is lent. Writing `b.half.n` while
  `&a.half` is used is E1321. The same goes for items of two lists,
  and for `&mut a.items` beside a borrow of an item in `b.items`. Not
  reported are a read of `b.half.n` while `&mut a.half` is used, and
  a call given `&mut a.half` and `b` itself, which may change
  `b.half`: keep the two objects apart there. The two
  are apart where the objects are: one is an `own` value, they are of one generic
  type at different type arguments (`Box[int]` and `Box[str]`), or each local
  holds an object the function made or was given, and not the same one. A list
  written out, a comprehension, `a + b` and `a[i:j]` make a list, as a
  constructor call makes an object:

  ```jac
  struct Half {
      has n: int = 0;
  }

  obj Box {
      has half: Half = Half();
  }

  def both(a: &mut Half, b: &mut Half) -> int {
      a.n = 1;
      b.n = 2;
      return a.n;
  }

  def beside_a_new_one(given: Box) -> int {
      made = Box();
      return both(&mut made.half, &mut given.half);
  }

  with entry {
      print(beside_a_new_one(Box()));
  }
  ```

  ```output
  1
  ```
- **A borrow may walk through managed values**: `cur = &cur.next` in a
  loop, while another field of the managed root is written.
- **A borrow read through another borrow is of what that one borrows.** With
  `kids: &list[Node] = &node.kids;`, `node = &kids[0];` may outlive `kids`, a
  local of the loop's body. A conditional points a borrow at the one it picks:
  `cur = &a if first else &b;`.
- **A list read out of a shared borrow lends its items as the borrow does.**
  In `def first(node: &Node) -> &Node { kids = node.kids; return &kids[0]; }`
  the item is `node`'s, and so is one of a list that a pattern binds in a
  `match node`. That is so only while the local names that one list: the item
  is the local's, and cannot be returned, if the local is assigned again or
  was read from an owner or a `&mut` borrow.
- **A `&` parameter is a borrow in the function too.** A list, a dict, a
  `Callable`, an iterator or an object a function is lent may be read,
  iterated, called, held in a local and lent on: to a `&` parameter, to a
  builtin that consumes it, to a raw address intrinsic (`__addr_obj`), to a
  C, C++ or Rust function (a foreign function's parameter borrows for the
  call unless it is declared `own` or `lin`, or its interface gives it as a
  callable the library keeps: each function of a C++ library, a template's
  instance among them, is foreign), to a function or a walker of another
  space's module (what crosses is copied, and what comes back holds nothing
  of it), and to `flow for v in &xs`, whose
  iterations are joined at its closing
  brace. Stored in a field, a global or a container, returned (unless the
  function declares its result a borrow), given by value to a parameter
  that may keep it, given to `hold`, whose reference C keeps until it is
  released, or given for a C++ library's `std::function` parameter, which
  the library keeps past the call, it is E1306, and so is a closure or an
  iterator that captures it. A call through a union of classes lends where every member's
  method takes the parameter as `&`; a call through `any`, or a value given
  through a cast, gives it by value. A `str` or `bytes` that is lent and kept
  is kept as a copy, which no program can tell from the string itself, and
  is no E1306.
- **A borrowing parameter takes a borrow or a bare name**: `peek(&a)` and
  `peek(a)` both lend `a` to `def peek(b: &Buffer)`. Lending `&a` to a
  `&mut` parameter is E1328: write `&mut a`.
- **A function value's parameter lends as a def's does**:
  `lambda (x: &Buffer) -> int { ... }` takes `x` as `def f(x: &Buffer) -> int`
  does, and its type is `Callable[[&Buffer], int]`; a lambda given where that
  type is wanted takes its unannotated parameter the same way. A call through
  a value of the type, `f(&b)` or `f(b)`, lends `b` for the call, and
  `f(&mut b)` or `f(b)` to a `Callable[[&mut Buffer], None]` lends it mutably,
  a struct too, so the call changes `b` itself (`f(&b)` there is E1328).
  Storing the parameter beyond the call or returning it
  by value raises E1306. A function that takes its argument by value cannot
  satisfy this signature (E1053).
- **A method taken as a value keeps its modes**: with `def by_name(self: &Self, other: &Held) -> int`,
  `Held.by_name` is a `Callable[[&Held, &Held], int]` and `h.by_name` a `Callable[[&Held], int]`, so
  either is given where a function of those modes is wanted.
- **A function value takes a struct that holds a borrow, too**: with
  `struct Seen { has at: &Buffer; }`, `f(Seen(&b))` through a
  `Callable[[Seen], int]` lends `b` for the call. What the call returns may
  borrow `b`, so a `Seen` returned through a `Callable[[Seen], Seen]` is used
  while `b` lives. A function that may keep what the parameter borrows is not
  used as a value (E1346): call it by its name.
- **A callable can return a borrow.** A function or lambda of type
  `Callable[[&Buffer], &Buffer]` can return its input. For example,
  `lambda (b: &Buffer) -> &Buffer { return b; }` has this type. The result
  must stay within the lifetime of the borrowed inputs and any loans the
  callable captures. Returning a reference to a local owner through such
  a callback raises E1306. Keep the result's `&` or `&mut` in the signature
  when passing the callable on. A struct is borrowed the same way: with
  `turn: Callable[[&mut Dial], &mut Dial]`, `turn(&mut dial).at += 1` changes
  `dial`, `held: &mut Dial = turn(&mut dial)` keeps it lent while `held` is
  used, and `copied = turn(&mut dial)` is a copy.
- **A shared borrow is not lent on mutably** (E1331): with `b: &Buffer`,
  `bump(&mut b)` and `bump(b)` to `def bump(b: &mut Buffer)` would change
  what `b` was lent to read. Nor does it give away an exclusive borrow it
  leads to: with `struct Pen { has at: &mut Buffer; }`, a method that takes
  `self: &Self` cannot return or yield `self.pen`, since two calls would
  give two exclusive borrows of one buffer. Take `self: &mut Self`.
  Giving `self.pen` to a parameter taken by value, keeping it in a list or
  copying it in a closure gives it away too. A `match` that only reads what
  the shared borrow leads to is a read: `match self.tray { case
  Tray.Holding(pen): return pen.at.n; ... }` is accepted, and `pen` is a
  shared borrow there.
- **A native reference member keeps its own loan.** Suppose a class declares
  `has open: &mut Source;` where `Source` is a class imported from C++.
  Through `self: &Inputs`, a direct call such as `self.open.next()` can
  update that native object if the method returns a number, a Boolean or
  no value. The field stays bound to the same object. Taking a new mutable
  reference through the shared receiver is still E1331. A live reference
  to the same native object conflicts with the update (E1302).
  A second managed handle to that object follows the same rule. Rebinding
  the second handle to a fresh native object lets you use it independently.
- **A borrow read where its value is wanted is a copy**: a `&int`, a
  `&ptr[T]` or a `&` of a struct (`def n_of(s: &Slots) -> &int`) given to a
  parameter of that type taken by value (`plus_one(n_of(s))`), returned as
  the value (`return n_of(s)` from a function declared `-> int`), stored in a
  field, put in a list, a dict or a tuple, is a copy, which carries what the
  type carries: nothing, for plain data, so it may be kept there. In a generic
  function, a `&T` is read as a `T` where `Copy` of the module `rust` bounds the
  parameter (`def twice[T: Copy](a: &T) -> tuple[T, T]`). `Copy` holds of numbers,
  `bool`, `str`, `bytes`, plain enums, structs of such fields without a
  `__del__`, and tuples and arrays of them. Without the bound it is E1306, for
  `T` may be a type that owns what it holds.
- **A local declared `&T` of a type that is copied where it goes is the
  value**: a number, a `bool` or a `str`, written so (`n: &str`) or
  reached at a generic's instance (`n: &N` where `N` is `int`). It may be given
  any value of the type, a managed list's item among them
  (`for el in xs { n: &str = el; }`), lends nothing, and is no borrow for any
  rule: no E1323, and what it was read from may be moved or ended while it is
  used. A `&` local of a struct, a fixed array, an object or a pointer borrows it.
- **A field that borrows holds the reference: what it is given is lent**,
  whatever the field's type. The rule above is about a place that holds the
  value, a local; `has src: &str;` holds the text it is given, and
  `Cursor(src=&text)` (or `Cursor(src=text)`) of a text made when the program
  runs lends `text` to the struct, which carries it as it would an object
  ([A struct that holds a borrow](#a-struct-that-holds-a-borrow)). While the
  struct is used, `text` is not assigned, grown (`text += "x"`) or deleted
  (E1303, E1304), and the struct is not returned or kept past it (E1306). A
  struct made inside a loop over a text made in the same turn, and used in
  that turn, is accepted. A text literal or a compile-time constant lives as
  long as the program, so a struct made of one carries nothing. A temporary
  (`Cursor(src=&("ab" * n))`) ends with its statement: the struct is used within
  it, and bound to a local it is E1323. So is a
  module's `glob` that can change, a text or an object, given to such a
  field by `&` or by name, or lent to a function or a generator whose result
  keeps it (`cursor_of(&shown)`): anything may assign a global, and nothing
  bounds how long its value lives past the statement. A local is the remedy: `t = shown;` holds
  the value, and the struct borrows `t`. A field of a
  number or a `bool` (`has n: &int;`) holds a copy of the value, which nothing
  ends.
- **A `&mut T` is the place of a T**, for every `T`: a number, a `bool`, a
  `str`, a list, an object or a struct. With `at: &mut int`, reading `at` reads
  the place, `at = 3` and `at += 1` store in it, and the caller's variable,
  field or item changes ([A borrow of a place](#a-borrow-of-a-place)).
- **A fixed array can be borrowed as a whole.** A parameter, local or result
  of type `&array[u8, 4]` reads the original array. A shared field can hold
  that borrow too. While the borrow is live the array cannot be changed.
  Use `&mut array[u8, 4]` for a parameter, local or result that writes the
  caller's elements or replaces the whole array. Assigning the result to
  an ordinary local makes an independent copy. The array must outlive every
  borrow. A field of type `&mut array[u8, 4]` remains unsupported (E5090).
- **A function value whose result borrows what the value holds carries that borrow**: a closure that
  returns a view of a local it captured, and a method read from its object
  (`look = rack.view`, with `def view(self: &Self) -> View` or `-> &Shelf`), whose result borrows the
  object the value holds. Such a value is held, called, given to a function and returned to who lent it as the
  view itself is. Returned, or kept in a field, past the local it borrows it is E1306; made of an
  object no name holds (`look = Rack().view`) it is E1323; and while what a call of it gave is
  used, the local is not assigned (E1303), deleted, or left behind (E1304). A function value whose
  result borrows nothing (`-> int`) holds its object by itself, and goes anywhere.
- **A borrow of a struct is its place**: a local bound to `&mut p` and a
  function declared `-> &mut P` reach the struct they lend, and change it,
  rather than a copy ([Places](structs.md#places)).
  A lambda or nested `def` can carry a borrow of a struct or fixed array
  through `self`, a borrowed parameter or a borrowed local. It sees the
  original storage. Writes through a mutable borrow change that storage.
  You can call the closure, keep it in a local or in a list, set or dict that
  is itself a local, or lend it to a `&Callable` parameter. The closure may
  never be returned, stored in a field, a global or a container that outlives
  the function, or given to a parameter that
  takes a `Callable` by value, which could keep it (E1306), and neither may
  a closure that holds it. A closure made inside a closure is judged as the
  outer one is, to any depth: a closure that returns, stores or gives by
  value one that carries the borrow is E1306 there. An iterator made from
  such a struct carries the borrow the same way (below), an iterator whose
  items are such iterators carries what they carry, and a generator
  expression inside a closure and a closure inside a generator expression
  are judged alike.
- An owned value takes what it borrows along when it moves: into a generator
  or a constructor, or out of a field (`steps = walk.steps`). An object with a
  field declared `own Iterator[T]` or `own Callable[...]` carries what the
  iterator or the closure borrows, and one bound `own` ends where its scope
  does, as one that owns a value with a `__del__`: what only the closure still
  holds ends then.
  A field declared `own F`, for a type parameter `F`, does the same for the
  closure or iterator it is given. So does the result of a function that takes
  the closure as `own` and only puts it into the object it returns
  (`def watch_of(seen: own Callable[[int], int]) -> own Watch { return
  Watch(seen); }`). A function that keeps the closure anywhere else is still
  refused a borrowing one (E1306).
  The closure or iterator keeps those loans when it leaves the object again:
  read out of the field (`seen = watch.seen`), or given back by a function or a
  method that took the object as `own`. The object keeps them when it moves
  into another one's `own` field.
- **A type parameter's value may be borrowed**: `def larger[T: Measure](a:
  &T, b: &T)` lends what each call gives, and `def grow[T: Measure](a: &mut
  T)` reaches it: a class's object, or the struct a variable holds. A borrowed
  parameter of a type that is no type parameter, no `ptr[T]` and no reference, `n: &int`,
  is E1159: take the number itself, or its place with `&mut int`. A method of a
  generic struct that returns `&mut T` gives the place of the value for every
  type the struct is used with
  ([A borrow of a place](#a-borrow-of-a-place)).

```jac
obj Player {
    has name: str = "",
        score: int = 0;
}

obj Link {
    has v: int = 0,
        next: Link | None = None;
}

obj Chain {
    has head: Link | None = None,
        steps: int = 0;
}

def find(c: Chain, want: int) -> Link | None {
    cur: &Link | None = &c.head;
    while cur is not None {
        c.steps += 1;
        if cur.v == want {
            return cur;
        }
        cur = &cur.next;
    }
    return None;
}

def lend_back(b: &Player) -> &Player {
    return b;
}

def bump(b: &mut Player) {
    b.score += 1;
}

def rebound -> int {
    p: own Player = Player(score=4);
    bump(&mut p);
    x = lend_back(&p);
    total = 0;
    for i in range(2) {
        t = lend_back(x);
        total += t.score;
    }
    bump(&mut p);
    y = lend_back(&p);
    for i in range(2) {
        t = lend_back(y);
        total += t.score;
    }
    return total;
}

with entry {
    p: own Player = Player(name="ada");
    name: &str = &p.name;
    p.score = 3;
    print(name, p.score, lend_back(&p).name);
    c = Chain(head=Link(v=1, next=Link(v=2, next=Link(v=3))));
    hit = find(c, 3);
    print(hit.v if hit is not None else None, c.steps, rebound());
}
```

```output
ada 3 ada
3 3 22
```

In `rebound`, `t` is bound in both loops; the second `bump` changes `p`
while no borrow of it that reaches there is used later: `x` is not used
after the first loop, and `y` is made after the `bump`.

### A borrow of a value made in place

A value made in place, such as what a call gives, a list display or a text put together, has no
name. It lives until its statement ends, and it may be borrowed for that long, wherever the borrow
goes within the statement: to a parameter, through a call whose result borrows it, or into a
struct, a tuple or a list given to a call.

```jac
struct Data {
    has text: str = "",
        n: int = 0;
}

def made(text: str) -> Data {
    return Data(text=text, n=len(text));
}

def bump(d: &mut Data) -> int {
    d.n += 1;
    return d.n;
}

def shown(pair: tuple[&Data, int]) -> str {
    return f"{pair[0].text} {pair[1]}";
}

with entry {
    print(shown((&made("ab"), 1)));
    print(bump(&mut made("abc")));
}
```

```output
ab 1
4
```

- A borrow that is kept past the statement is E1323: one a local declared `&T` names, one held by
  a struct, a tuple or a list that a local, a field or a container is given, and one a function
  returns. `t: tuple[&Data, int] = (&made("ab"), 1);` is refused. Bind the value to a local first and
  borrow the local.
- A plain slice, an item of a `str` and what a class's `__getitem__` returns by value are made in
  place too: a borrow of `rows[1:]`, with a `bytearray` or a tuple, is refused where it is kept. A
  list's `&rows[1:]` is a [span](collections.md#spans), which borrows the list itself.
- A module's `glob` is kept for as long as the program runs, so what it begins with may borrow only
  what lasts as long: a [`glob:priv` its module only reads](#a-borrow-of-a-global), or another
  `glob`'s own storage, which is a struct held by the `glob` or a
  struct or an array inside that one. `glob view: Held = Held(&kept);`, of a struct `Held` with a field
  `at: &Data`, is accepted
  where `kept` is a `glob` of type `Data`, and `view` sees what `kept` is changed to. A value made
  in place, an item of a list and a field of an object are E1323 there.
- The statement is the one the value is made in. The test of an `if` or a `while` is a statement
  of its own, what the header of a `for`, a `with` or a `match` makes lives until that whole
  statement ends, and what a comprehension's item makes ends with its turn, as
  [Memory](memory.md) sets out.
- `&mut` of a struct made in place lends the copy the call gave, which is read by nothing else
  once the statement ends. So does calling on it a method that declares `self: &mut Self`, or one
  that changes it and gives back a borrow of it (`-> &mut Self`), as the calls of a builder do:
  `Tally().add(1).add(2).total()`. Assigning a field of it (`made("ab").n = 1`), or calling a
  method that changes it and declares neither, is E1504, for nothing could see the change.
- A number, a `bool` or a pointer computed in place has no storage a `&mut` could name: `&mut (n +
  1)` is E1330. Given without `&mut` to a `&mut int` parameter, it is held for the call.
- What a struct made in place borrows is not the struct's own, so a result that borrows only that
  may be kept. `Edit(to=&mut rows).place()`, where `place` returns `&mut self.to` of a field
  `to: &mut list[int]`, lends `rows`, and not the `Edit`, so it may be returned where a borrow of
  `rows` may.
- A result kept by count is no borrow. `rows = first(&made())`, where `first` gives `&list[int]`
  and `rows` has no ownership mark, holds the list itself, so it is accepted.

### A borrow of a place

A `&mut T` parameter or local is the place of a `T`: the variable, field or
item it was lent. This holds for a number, a `bool`, a `str`, a list or an
object as it does for a struct.

```jac
import from jaclang.ownership { swap }

obj Player {
    has name: str = "",
        score: int = 0;
}

def raise_by(at: &mut int, n: int) {
    at += n;
}

def put[T](at: &mut T, v: T) {
    at = v;
}

with entry {
    p = Player(name="Ada");
    raise_by(&mut p.score, 5);
    put(&mut p.name, "Bea");
    print(p);
    counts = [1, 2, 3];
    raise_by(&mut counts[1], 10);
    print(counts);
    (a, b) = (1, 2);
    at = &mut a;
    at = 10;
    at = &mut b;
    at = 20;
    print(a, b);
    swap(&mut a, &mut p.score);
    print(a, p.score);
}
```

```output
Player(name='Bea', score=5)
[1, 12, 3]
10 20
5 10
```

- `at = value` stores in the place. `at = &mut other` lends `at` another
  place, and `at = &mut a if early else &mut b` the one chosen, as does a `do`
  block that gives a `&mut`. `kept = at` copies what the place holds.
- **A conditional gives the loan its arms give.** After
  `slot = &mut d[k] if k in d else None`, `slot` is a `&mut float | None` and
  `slot += 1.0` (once it is not `None`) changes the entry. The same holds where
  an arm is a call that lends, `t.slot(1) if ready else None`, and where the
  conditional is what a `match` is of. Where the other arm is a value,
  `t.slot(1) if ready else 7.5`, the result is a value: what the place holds is
  copied.
- Every way to assign the name stores in the place: an unpacking,
  `kept = at = value`, `at := value`, the target of a `for`, and the name after
  `as` in a `with` or a `match`. `for at in [1, 2]` leaves 2 in it.
- What is stored stays where the place is, so a `value` that carries a borrow
  is held to that: `at = View(&local)` in a function that is lent `at` is
  E1306, and in the function that owns the place, what `value` borrows is not
  changed while the place is read (E1303).
- A list, a dict or an object is reached two ways: `at.append(1)` changes the
  list the place holds, and `at = [1]` puts another list there. Other names of
  the first list keep it.
- `&mut at` lends the place on. A closure that captures `at` stores in it.
- `at: &mut (T | None)` is the place of an optional, and of a union likewise:
  `at = None` stores in it. Once a test finds a value there, `&mut at` may be
  given where a `&mut T` is taken: after `if count is not None`,
  `raise_by(&mut count, 1)` changes the number inside. Where no type is asked,
  as in `at = &mut count`, it is the place of the optional whatever it holds.
- What may be lent is a local, a parameter, a field, a `glob`, an item of a
  list, of an `array` or of a `ptr`, the value a dict holds for a key, and
  another `&mut`. A temporary may be lent too; what is stored in it is dropped
  after the call.
- **The value of a dict is a place while its key is there**: after
  `at = &mut counts["wren"]`, `at += 1` changes the dict, which is lent for as
  long as `at` is used, so `counts["crow"] = 1` before that is E1302. A key the
  dict does not have is a `KeyError` where it is lent, and adds nothing.
- A name declared `&mut T` is lent the place its value names, with or without
  `&mut`: `at: &mut int = counts["wren"]` is `at = &mut counts["wren"]`.
- **A name declared alone is lent no place yet**: after `at: &mut int;`, the first
  `at = &mut count` lends it one, in a branch too. `(at, n) = (1, 2)` stores in the place, so
  before that it is E1344.
- `at = &mut named`, where `named` is a `&mut` itself, lends the place `named` names, so `at` may
  outlive `named`, and a tuple or an object it is read out of. It is E1304 where the value itself
  ends first.
- One place is lent to one `&mut` at a time: `both(&mut p.x, &mut p.x)` is
  E1302, and so is `grow(&p.rows, &mut p.rows[0])`. A part of what an `imm`
  name froze is not lent (E1309), nor a part of what is lent by `&` (E1331).
- **A receiver is lent its place where the type is no object**: in
  `impl str(Sink)`, a method declared `self: &mut Self` writes the caller's
  text. `self` is a keyword and is not assigned, so bind it first:
  `at = &mut self; at += text;`. `Sink.write(&mut text, "a")` lends it the same.
- **Some places cannot take a whole value**, and lending one to a function
  that may store one, or storing one through a name that was lent it, is E1347:
  an `own` name that is also given on, returned or captured, an `own` parameter,
  a `glob` of a narrow number, such as `i32` or `f32`, which is kept in a wider
  word, and a place declared `T` where an
  `at: &mut (T | None)` may store a `None`. A function that only
  reads the number, or changes the object, takes them. One that lends the place on to a
  function it is given is judged by that function, where the call gives a lambda or names it:
  `apply(self, lambda (t: &mut Tally) -> None { t.n = 1; })`.
- **A list seen as another type** keeps its items as they were made, so lending one of
  them as what it is not raises a `TypeError`:
  `seen = held as list[any]; put(&mut seen[1]);` where `held` is a `list[int]`.
- **An `own` local takes a whole value** where nothing else is done with its
  ownership: the store ends the old value, and the scope's end lets go of what the
  local holds then. That value may be one the function took from somewhere
  else, which is why such a local cannot be given on (E1347).
- **A generator and a coroutine keep the place** that a parameter declared `&mut T` is
  lent, until their last use: after `steps = stepped(&mut n)`, `n = 5` is E1302 while
  `steps` is used later.
- A CPython or JavaScript space has no places, so a store of a whole value through a
  `&mut str`, list or object is E5090 there, and a `&mut` of a number is E1159.
- A borrow of a place that may be absent is `&mut T | None`:
  [A borrow that may be absent](#a-borrow-that-may-be-absent).
- **A task is lent the place too**: `t = flow raise_by(&mut n, 5)` stores in
  `n`, which is held until `wait t`.

**A result may be a place too.** `-> &mut T` gives the place of a part of what
the function was lent, and the call is a name for it:

```jac
struct Page {
    has lines: int = 0,
        title: str = "";

    def count(self: &mut Self) -> &mut int {
        return &mut self.lines;
    }
}

def larger(a: &mut int, b: &mut int) -> &mut int {
    return a if a > b else b;
}

def raise_by(at: &mut int, by_much: int) {
    at += by_much;
}

with entry {
    page = Page(title="one");
    at: &mut int = page.count();
    at = 5;
    raise_by(page.count(), 2);
    lines = page.count();
    lines += 100;
    print(page, lines);
    low = 3;
    high = 9;
    top: &mut int = larger(&mut low, &mut high);
    top = 0;
    print(low, high);
}
```

```output
Page(lines=7, title='one') 107
3 0
```

- A `&mut` name bound to the call stores through it, and an argument lends it
  on. Anywhere else the call is read as the value the place holds, so
  `lines = page.count()` is a copy.
- The place is a part of a `&` or `&mut` parameter, a `glob`, or another
  `&mut` the function was given. A place of a local, or of a parameter given by
  value, is E1306.
- What the place is a part of is lent for as long as the name is used: a second
  one, or a new value for the owner, is E1302. A place of a value made in
  place ends with the statement: `at: &mut int = Page().count()` is E1323.
- A method that gives `-> &mut Self` of an object gives the object. It is no
  place to store another object in, and a store through it raises `TypeError`.
- A CPython or JavaScript space has no place of a number, so there `-> &mut int`
  is E1330.

**A field may keep a place.** `has at: &mut T` keeps the place its object is made
with, for every `T`, and reads and writes go to that place:

```jac
struct Dial {
    has at: &mut int;

    def turn(self: &mut Self, by_much: int) {
        self.at += by_much;
    }
}

def dial_of(at: &mut int) -> Dial {
    return Dial(at);
}

with entry {
    low = 1;
    high = 10;
    dial = Dial(&mut low);
    dial.turn(4);
    dial.at = dial.at * 2;
    dial.at = &mut high;
    dial.at = 0;
    print(low, high);
    rows = [1, 2, 3];
    middle = dial_of(rows[1]);
    middle.turn(40);
    print(rows);
}
```

```output
10 0
[1, 42, 3]
```

- `dial.at = value` stores in the place, and `take(dial.at)` and
  `swap(&mut a.at, &mut b.at)` exchange what the places hold. `dial.at = &mut
  other`, or a call that gives a `&mut`, points the field at another place. In
  `init`, the first assignment gives the field its place: `self.at = at`.
- `&mut dial.at` lends the place on, and so does the field given where a
  `&mut T` is taken.
- The object is a borrower ([A struct that holds a
  borrow](#a-struct-that-holds-a-borrow)). What the place is a part of outlives
  it: a place of a local, or of a parameter given by value, is E1306 once the
  object is returned or kept, and a place of a value made in place is E1323
  once the object outlives the statement. While the object
  is used, a second borrow of the place or a new value for its owner is E1302,
  and a write of a field it goes through, on an alias, is E1321.
- A function that stores in a field of one parameter a place of another keeps
  it, so the caller is held to the same: after `aim(&mut dial, &mut n)`, `dial`
  borrows `n`.
- A `glob` of a narrow number, such as `glob low: i32 = 0`, has no place to
  keep, so lending it to a `has at: &mut i32` is E1330.
- A field given an object that no variable, field or item holds, such as `self`
  in `return Pen(self)`, is that object: its fields are changed through it, and a class
  that stores a whole new object in the field is E1347.
- A generic class with such a field is compiled for each type it is made of.
- A field may be absent: `has at: &mut T | None = None` is None or a place, as
  [any borrow that may be absent](#a-borrow-that-may-be-absent) is. It is pointed
  at another by `x.at = &mut other` and at nothing by `x.at = None`.
- An item of a list or a tuple, or a value of a dict, may be a place too:
  [A place as an item](#a-place-as-an-item).
- A CPython or JavaScript space has no place of a number, so there a field
  declared `&mut int` is E1330.

### A borrow that may be absent

`&T | None` is a borrow of a `T` or None, and `&mut T | None` is a place of a
`T` or None. A parameter, a name, a field, an item and a result may be
declared so.

```jac
struct Seat {
    has row: int = 0,
        taken: bool = False;
}

def free_seat(seats: &mut list[Seat], row: int) -> &mut Seat | None {
    for seat in &mut seats {
        if seat.row == row and not seat.taken {
            return seat;
        }
    }
    return None;
}

def row_of(seat: &Seat | None) -> int {
    return seat.row if seat is not None else -1;
}

def count_up(at: &mut int | None) {
    if at is not None {
        at += 1;
    }
}

with entry {
    seats = [Seat(1, True), Seat(2), Seat(2)];
    seat = free_seat(&mut seats, 2);
    if seat is not None {
        seat.taken = True;
    }
    print(free_seat(&mut seats, 1) is None, seats[1].taken);
    best: &Seat | None = None;
    print(row_of(best));
    best = &seats[2];
    print(row_of(best));
    found: int | None = 3;
    count_up(&mut found);
    count_up(None);
    print(found);
}
```

```output
True True
-1
2
4
```

- **`&mut T | None` and `&mut (T | None)` are two types.** The first may hold no
  place: `at = None` leaves it none, and nothing is stored. The second is always the
  place of an optional, and `at = None` stores None in it. The first is written
  without parentheses around the borrow (E1348).
- **Test it, then use it as a `&T` or a `&mut T`.** After `if at is not None`, `at += 1`
  and `at = 5` store in the place, and `&mut at` lends it on. Without the
  test, a read or a store raises where the borrow is absent:
  AttributeError for a field or a method, TypeError for a whole value.
- `at = &mut other` points the name at another place. `kept = at` copies the
  value, or None.
- Nothing is stored through a `&T | None`, so an assignment always points it at what
  is given: `best = seat` is `best = &seat`, whether `seat` is a value or a borrow.
- Through a `&mut T | None`, `at = value` stores the value. What points it elsewhere
  is `&mut other`, None, or another `&mut T | None`. A bare `at = other`, where `other`
  is a `&mut T`, is refused (E1328): write `&mut other`.
- What is given to one is a borrow (`&mut n`), None, or an optional, `&mut found`
  where `found: int | None`, which lends the place of the value that is there and
  is None where none is.
- It is held to all that a borrow is, by the same codes: what it borrows is not
  changed while it is used (E1302, E1303), it outlives none of it (E1304, E1306, E1323),
  and an `own` name takes a whole value only where it is a local that is not given on (E1347).
- An object of a class that derives from `T` is lent to a `&mut T | None` as it is to a
  `&mut T`, and so is a `&mut` of such a class, or one that may be absent. Its methods
  and fields are changed through it. A function that stores a whole `T` is not lent one
  (E1347), for the place holds the derived class.
- A generator and a coroutine keep the place that a `&mut T | None` gives them, so it
  is lent until their last use.
- A CPython or JavaScript space has no places, so a store of a whole value through a
  `&mut T | None` is E5090 there. A change of the object it borrows is not.

### Reference loops

`for x in &xs` lends each element shared and `for m in &mut xs` lends each
mutably, so a write through `m` changes the list's element. The list
cannot grow while it is lent mutably (E1302). For a list of
[structs](structs.md) the loop variable is the element itself; see
[Packed lists](packed-lists.md).

Through `&mut`, `m` is [the place of the item](#a-borrow-of-a-place), whatever
its type: `m += 1` over a list of numbers and `m = Buffer()` over a list of
objects store in the list. An `array` is walked in the same way. The name is
the loop's: read after the loop, it is E1344, and an assignment there makes
another variable. A variable that holds a value already can't be that name
(E1452). A CPython or JavaScript space lends the value and not its
place, so there a loop over numbers is E1330.

`enumerate`, `zip`, `reversed` and `iter` give the places on: in `for (i, n) in
enumerate(&mut xs)` and `for (a, b) in zip(&mut xs, &ys)`, `n` and `a` are items of
`xs`, which is lent for as long as the iterator is used. Any other function that
would read `&mut xs` as an iterable (`sorted`, `list`, `sum`), and a `&mut` of a set
or of a dict's view, is E5090: what it gave would be a copy, and the store lost.

A comprehension's clause lends as the statement does, and so does a generator
expression's: `[bump(&mut m) for m in &mut xs]` changes the elements of `xs`, and
the list it gives holds the values. `xs` is lent until the comprehension ends,
or for as long as the generator, or a borrow in the result, is used.

What borrows the variable of `for x in &xs` borrows `xs`. A function that is
lent the list may return `x` as a `&` result, or a struct that keeps a borrow
of it, and a loop over a local's list may not (E1306). A struct that keeps
one holds off a change to the list for as long as it is used (E1303). A loop
over structs does not assign `x` itself, which would write the list's element
through a shared borrow (E1320). Returning, storing or giving `x` by value copies
a struct and shares an object, and lends nothing.

A borrow of the loop's variable is a borrow of that turn's item, so
`if best is None or m.n > best.n { best = &mut m; }` keeps the largest one seen,
and the next turn reads its own item beside it. `for x in xs`, with no `&`, copies
each struct into `x`, so a borrow of `x` ends with its turn: one that a later
turn or the code after the loop reads is E1303.

```jac
obj Buffer {
    has n: int = 0;
}

with entry {
    xs: own list[Buffer] = [Buffer(n=1), Buffer(n=2), Buffer(n=3)];
    t = 0;
    for x in &xs {
        t += x.n;
    }
    for m in &mut xs {
        m.n = m.n * 10;
    }
    print(t, [x.n for x in xs]);
    counts = [1, 2, 3];
    for n in &mut counts {
        n *= 2;
    }
    print(counts);
}
```

```output
6 [10, 20, 30]
[2, 4, 6]
```

### A borrow of a global

A `glob:priv` with a value of its own that its module only reads lasts as long as the
program, and so does a borrow of it. It may be returned, kept in a struct, a list or
another global, and held by a closure.

```jac
obj Table {
    has names: list[str];

    def at(self: &Self, i: int) -> str {
        return self.names[i];
    }
}

glob:priv table: Table = Table(names=["one", "two"]);

def shared -> &Table {
    return &table;
}

with entry {
    held: list[&Table] = [shared(), &table];
    print(held[0].at(0), held[1].at(1));
}
```

```output
one two
```

The module only reads it when every use of the name, in the module's own file, its
annexes and its tests, is one of two: under `&` (`&table`, or `&table.names`, a field
reached through it), or as the receiver of a method declared `self: &Self`. Assigning it,
deleting it, lending it by `&mut`, calling a method that may change it, or giving it or a
field of it by value makes it a global that can change, whose borrow is E1323 past its
statement. So is a `glob` that is not private, and one that is thread local.

What a borrow reaches through an object is under the usual rule, since that object may have
other names. `table` above was made by its class where it is declared, so no other name
holds it, and `&table.names` lasts too. `glob:priv found: Table = made_elsewhere();` may be
held by another name: `&found` lasts, and `&found.names` is E1323. A borrow made from a
lasting one in a function (`part = shared().view()`) may be used there, where a call that may
write a field it reads through is E1322, and is E1323 when it is kept past the function.

A borrow says nothing about threads. Giving one to a thread needs a type that threads may
share, as any borrow does (E1308).

### Interior mutability

A shared borrow can call a method marked `@interior` to replace the
private value stored in a struct. The struct holds that value inline. Two
borrows see changes to the same location, while copying the struct gives the
copy its own location.

```jac
import from jaclang.comptime { interior }

struct Sample[T] {
    has:priv last: T;

    @interior
    def replace(self: &Sample[T], value: T) -> T {
        before = self.last;
        self.last = value;
        return before;
    }

    def read(self: &Sample[T]) -> T {
        return self.last;
    }
}

def update(a: &Sample[i32], b: &Sample[i32]) {
    print(a.replace(i32(3)), b.read());
}

with entry {
    sample = Sample[i32](i32(2));
    copied = sample;
    update(&sample, &sample);
    print(copied.read());
}
```

```output
2 3
2
```

The contract applies to a synchronous method with a shared receiver in
native or wasm code. Its struct must have exactly one `has:priv` field
of a type that is copied whole, as `Copy` of `rust` requires, and that holds no
borrow: a number, a Boolean, an enum, text, or an optional, a tuple or a struct
of those. The compiler checks each concrete type argument against this rule.
Arguments and a return value, if present, have that same type (E1492). The
method may use `self` only for direct reads and assignments of that field
(E1655). Ordinary shared borrowers still cannot assign to the field, and the
struct's other methods read an optional, a tuple or a struct held in it only as
a whole copy, since a borrow of it would see it replaced (E1342).

This operation provides no synchronization. A call can change shared
storage, including when reached through another function. The same
restrictions as for other shared writes apply to `@reads` and parallel
work. An object containing such a cell cannot be frozen with `imm`
(E1311).

A struct or a sum that holds such a cell, at any depth, is one place that every use of
its name reaches. A function a thread or a task runs, and the body of a parallel
`flow for`, may not use one held by a global or by a local outside it (E1308).
An argument is a copy, so `flow work(sample)` gives the task a cell of its own.
Threads that change one value share it by a `threading.Shared` or an atomic.

### Pointers

A pointer is not followed: a `ptr[T]` is an address, as C has it, and the rules
follow owners and borrows. A pointer a C++ class's member gives into its object
(`s.data()`, `s.c_str()`) is a loan of the object
([A pointer into an object](../interop/c-modules.md#a-pointer-into-an-object)).
Held in a local, it keeps the object lent while the local is used, so moving
the owner meanwhile is E1304; returned from the function that owns the object,
or stored in a global or a field, it is E1306. Given by value to a parameter
whose type is a pointer, it lends the object for the call and no longer,
whatever function takes it, Jac's or foreign: the owner may be moved once the
call returns. Only a Jac function that returns the pointer it was given, or one
computed from it, and stores it nowhere gives the loan on: its result is a loan
of the same object.

What a method reaches through a pointer counts as its receiver's own where the
receiver is an `own` local. Two owners whose methods each lend a place through a
pointer (a guard's, through the cell its pool holds) may therefore both be lent
mutably at once: that the two places differ is for the code that made the
pointers to see to. Through a field that holds a reference, two owners may reach
one object, and lending it mutably from both is E1302.

What else a function does with a pointer it was given is not followed. One that
stores it where it outlives the call has made C's mistake, and nothing refuses
it: below, `last` points into a string that `noted` has ended.

<!-- example: not checked: it reads freed memory, which is what it shows nothing refuses -->
```jac
import from libcxx { std_string }

glob last: ptr[i8] = ptr[i8]("");

def remember(t: ptr[i8]) {
    last = t;
}

def noted {
    s: own std_string = std_string.make_ptr_i8(ptr[i8]("a string of its own"));
    remember(s.c_str());
}
```

A borrow read through a pointer (`&p[0]`, `&mut p[0]`) is a loan of every place the
pointer was made from, whatever locals, structs, arithmetic and calls it went through. In a
class that keeps its values in memory of its own that place is the object, whose field
the pointer was read from, so a method lends a value it finds:

```jac
import from c {
    def malloc(n: int) -> ptr;
}

import from jaclang.comptime { sizeof }

struct Row {
    has n: int = 0;
}

struct Bucket {
    has at: ptr[Row];

    def row(self: &Self) -> &Row {
        unsafe {
            return &self.at[0];
        }
    }
}

obj Table {
    has rows: ptr[Row];

    def bucket(self: &Self, i: int) -> Bucket {
        return unsafe { Bucket(at=self.rows + i) };
    }

    def get(self: &Self, i: int) -> &Row {
        b = self.bucket(i);
        return &b.row();
    }
}

with entry {
    t = Table(rows=ptr[Row](malloc(2 * sizeof(Row))));
    unsafe {
        t.rows[1] = Row(n=7);
    }
    print(t.get(1).n);
}
```

```output
7
```

`get` borrows `t`, not `b`, which only holds the address. While the borrow lives `t` is
neither moved nor ended (E1304), and it does not leave a function that owns `t` (E1306).
A pointer made with `addressof(x)` lends `x`: `&addressof(x)[0]` of a local `x` is not returned
(E1306), and a second `&mut` of `x` beside it is E1302. A function that
borrows through a `ptr` parameter (`def row_at(p: ptr[Row]) -> &Row { return &p[0]; }`) lends its
caller what the caller made that pointer from. Such a borrow reads through the fields the
pointer's address went through, so a call that may write one of them is E1322 while it lives. The
item of a pointer is written only by an assignment to it that the program makes (`p[0] = v`), not
by an unknown call as such. A pointer that comes from a number, from `malloc`, or
out of memory another pointer reaches was made from no place, so a borrow through it is a loan of
nothing: how long that memory lasts is the program's to know, as it is for the pointer.

## Values that carry a borrow

A value carries a borrow when its type says so. A type carries a borrow if
it is:

- `&T` or `&mut T`;
- a class the import marks as lending (a Rust type with a lifetime); one whose
  Rust type holds a `&mut` (the `Option<&mut T>` that `VecDeque.front_mut`
  gives) lends mutably, so while it is used it is a `&mut` borrow of what it
  was lent from: `v = q.front_mut(); n = q.len(); print(v.is_some(), n)` is
  E1302;
- a closure or an iterator made from a borrow (`&Callable[...]`,
  `&Iterator[T]`, a lambda or a generator expression that names one), and a
  closure that captures a place bound `own` (below);
- a struct or an object with a field of such a type (`has src: &str;`);
- a list, set, dict, tuple or union whose item type carries.

One rule holds for every such value: **it never reaches a place that
outlives what it borrows** (E1306). It may be held in a local, read, called,
iterated, lent on (`&c`, `&mut c`, to a `&` parameter) and given by value to
a parameter whose type carries too, which is then lent what it carries for
the call and is held to the same rule. It is returned only by a function
whose result carries, and only when what it borrows was lent to that
function. It is not stored in a field of a type that carries nothing, a
module global or a container that is not a local of its own, not given to a
parameter that may keep it, not captured by a closure that escapes, and
yielded only by a generator whose items carry, and only when what it borrows
was lent to the generator ([What a generator yields](#what-a-generator-yields)).
Each of the cases above (a borrow of a local, a closure, an iterator, a `&`
parameter, a borrowed result) is that rule.

A function that stores what one parameter lends in another parameter's container or field
(`def keep(d: &mut VecDeque[&Ipv4Addr], a: &Ipv4Addr) { d.push_back(a); }`) keeps that borrow in
the other parameter, and says so to its callers, whatever crate or module they are in: a call of it
is judged as the store itself would be where the call stands. `keep(d, &a)` is E1306 at the call
when `a` ends before `d` does (an `own` local of the caller, given to a `d` the caller was lent), and
is no error when `d` lives no longer than `a`. A function that keeps it by calling another that
keeps it (to any depth, through a ring of functions that call each other too) keeps it the same
way. A type parameter is judged at the call: `def push[T](xs: &mut list[T], v: T)`
keeps what `v` borrows when `T` is given a type that carries, `list[Seen]` or `tuple[Seen, int]`
as much as `Seen`, and keeps nothing of a number. `swap(&mut a, &mut b)` keeps in each place what
the other's value borrows.

Memory a pointer names outlives every borrow a function has, so a value put there (`p.put(v)`) is
kept beyond the call. A function that puts a parameter's value there
(`def shelve[T](v: own T) -> ptr[T] { p = slot_of[T](); p.put(v); return p; }`), or gives it on to
one that does, says so to its callers. A call is judged by what its argument borrows:

| Argument of `shelve` | |
|---|---|
| A value that borrows nothing | Accepted |
| `Sight(of=&TABLE)`, of a `comptime` constant | Accepted: a constant never ends |
| `Sight(of=&xs)`, of a local or a `&` parameter | E1306 at the call |
| `Sight(of=&rows)`, of a global that can change | E1323 at the call |
| `Sight(of=&[1, 2])`, of a value made in place | E1323 at the call |

What a function puts there may have come out of a parameter it only borrows, such as a field's
value or what a closure in a field gives (`def fill(source: &Maker) -> ptr[Sight] { return
shelve(source.make()); }`): the call is then judged by what the argument holds, and not by the argument
itself.

What such a value borrowed is not known when it is read back (`p.take()`), and need not be: it
borrows nothing that ends.

A method of an `obj`, an operator's method among them, keeps a borrow in `self` in the same way,
and a constructor one in the object it makes or in another parameter. A call is judged by the method its
receiver's type names, so an override that keeps what the base's method does not is E1345, and so
is a method inherited beside another base's of the same name. A method that is called through an
interface does not say what it keeps: its body is judged as any other's, and a store there is
E1306. Nor does a function used as a value, of a `Callable` type: one that may keep what a
parameter borrows is refused where it becomes the value (E1346).

A closure is to what it captures what a function is to its arguments. One
that captures a value that carries may return it where its result's type
carries (`lambda -> Lens { return l; }`), and a call of a closure that carries
gives a result that carries what the closure carries: `x = c()` lives no
longer than what `c` borrows, and a function lent the closure
(`f: &Callable[[], Lens]`) gives back, from `f()`, a result that carries it
with its other arguments.

What a closure captures of the function's own is lent by its result in the
same way, whether the closure returns it or yields it. A nested generator may
yield `Lens(&held.buf)` of a local `held` of the function around it, and the
function reads each item. What it borrows of the function's `&` parameter it
may yield past the function, whose result is then `&Iterator[T]`. The result does not leave that function: returned,
stored or yielded on, it is E1306. While the closure or a result of it is still
used, writing `held` is E1303.

```jac
# expect: E1306
struct Mark {
    has n: int;
}

struct Seen {
    has mark: &Mark;
}

def total -> int {
    marks = [Mark(3), Mark(4)];
    def each -> Iterator[Seen] {
        for at in range(len(marks)) {
            yield Seen(&marks[at]);
        }
    }
    return sum([seen.mark.n for seen in each()]);
}

def past_its_owner -> Iterator[Seen] {
    marks = [Mark(3), Mark(4)];
    def each -> Iterator[Seen] {
        yield Seen(&marks[0]);
    }
    return each();
}
```

A value made from a borrow (a class's constructor given a `&` field, a
tuple, another crate's `Option[&T].Some(b)`) borrows what that borrow
borrows, wherever the borrow was taken: `found: &Position = ps[k]; return
Pinned(at=found);` returns what `ps` lends, and is accepted where the
function's signature says `ps` lends its result
(`ps: &list[Position] -> Pinned`); made from an item of a parameter taken by
value, or of a local, it is E1306.

The checker follows every value that carries a borrow, however it was made:
a `&x` held in a local, the result of any call that borrows from what it was
given (a `&` result, or a result whose type carries), a struct made with a
borrow, a literal that holds one, and what a borrow field holds, read from
the value that has it (`w.seen` of a view, `l.b` of a struct). A place whose type cannot say that it
carries a borrow (an `any`, a container whose item type carries none, a
module global, a field of a type that carries none) is one it does not
reach: `k = lend_back(b); kept.append(k)` and `a: any = Lens(b=b)` then kept
are E1306 where they are stored. A literal that holds one is judged where it
stands: given to `print` or iterated, it is consumed there.

```jac
# expect: E1306 x3
obj Buf {
    has n: int = 0;
}

struct Lens {
    has b: &Buf;
}

glob kept: list[any] = [];

def lend_back(b: &Buf) -> &Buf {
    return b;
}

def through_a_call(b: &Buf) {
    k = lend_back(b);
    kept.append(k);
}

def through_any(b: &Buf) {
    a: any = Lens(b=b);
    kept.append(a);
}

def borrow_of_an_owner {
    p: own Buf = Buf(n=5);
    x: &Buf = &p;
    kept.append(x);
}
```

No lifetime has a name. A result that carries a borrow carries what the
arguments its function may return carry (and a lent receiver), read from the
function's body, and no form says it more narrowly at a call. So a program that
is sound can be refused: `first_of` may return either argument, so its result is
taken to borrow `short` too, which may not be moved while `got` is used.

```jac
# expect: E1304
obj Buf {
    has n: int = 0;
}

def first_of(a: &Buf, b: &Buf, swapped: bool) -> &Buf {
    return b if swapped else a;
}

def finish(b: own Buf) {
    print(b.n);
}

with entry {
    long: own Buf = Buf(n=1);
    short: own Buf = Buf(n=2);
    got = first_of(&long, &short, False);
    finish(short);
    print(got.n);
}
```

### A match's subject

A `match`, and a `switch`, lends its subject to the statement, as an `if`
reads its condition where it stands: `match t` of a `t: &Thing` reads what
`t` lends, and gives nothing of it away. A name a case binds carries what it
is bound from carries, by the same rule:

- a capture of the subject itself (`case Thing() as x`, `case x`) carries
  what the subject carries: it is read, called and lent on in the case, and
  returned by value, stored in a global or captured by a closure that
  escapes, it is E1306;
- a field a case binds carries what reading it through the subject would: a
  borrow field (`case Window(seen=s)`) carries the borrow, a managed field
  carries nothing, and a number, a pointer or a struct is a copy;
- an owner matched by name (`match p` of `p: own Thing`) is lent shared to
  the statement: moved, deleted or replaced while a name bound from it is
  read after, it is E1304 or E1303, as with `x = &p`.

A name that several cases bind reads in each what that case binds:
`case Many(xs) if len(xs) == 0` and `case Many(xs)` after it both lend from the
subject, and the second may return `&xs[:]` where the subject may be returned.

```jac
obj Thing {
    has n: int = 0;
}

obj Window {
    has seen: &Thing;
}

def peek(t: &Thing) -> int {
    return t.n;
}

def seen_twice(w: &Window) -> int {
    match w {
        case Window(seen=s):
            return peek(s) + s.n;
    }
    return 0;
}

with entry {
    t: own Thing = Thing(n=4);
    w = Window(seen=&t);
    print(seen_twice(w));
}
```

```output
8
```

```jac
# expect: E1306 x2, E1304
obj Thing {
    has n: int = 0;
}

obj Window {
    has seen: &Thing;
}

glob kept: list[Thing] = [];

def finish(t: own Thing) -> int {
    return t.n;
}

def kept_from(w: &Window) {
    match w {
        case Window(seen=s):
            kept.append(s);
    }
}

def returned(t: &Thing) -> Thing {
    match t {
        case Thing() as x:
            return x;
    }
    return Thing();
}

def moved -> int {
    p: own Thing = Thing(n=3);
    match p {
        case Thing() as x:
            finish(p);
            return x.n;
    }
    return 0;
}
```

### Closures over a borrowed struct

A lambda or a nested `def` that names a struct the function borrows carries
the borrow: `self.n += 1` in `add` changes the struct `counted` was called
on, and `step` changes the `Meter` the caller lent `stepped`.

```jac
struct Meter {
    has n: int = 0;

    def counted -> int {
        add = lambda -> int {
            self.n += 1;
            return self.n;
        };
        add();
        return add();
    }
}

def twice(f: &Callable[[], None]) {
    f();
    f();
}

def stepped(m: &mut Meter) {
    step = lambda { m.n += 10; };
    twice(step);
}

with entry {
    m = Meter();
    print(m.counted(), m.n);
    stepped(&mut m);
    print(m.n);
}
```

```output
2 2
22
```

A closure that captures a borrowed local holds that binding until its
last use. For example, after `at: &Meter = &first` and
`read = lambda -> int { return at.n; };`, you can bind `at` to `&second`
after the last call to `read()`. Rebinding earlier conflicts with the
closure's loan (E1303 for a shared loan, E1302 for a mutable one).

The closure lives no longer than the borrow. A local list can hold it, and
then the list lives no longer than the borrow either: returning that list
(`listed`) is E1306. So is returning the closure itself, storing it in a field
or a global, giving it to a parameter that takes a `Callable` by value, lending
it to C with `hold`, which keeps it
([A callable C keeps](../interop/pointers-and-native-memory.md#a-callable-c-keeps)),
and returning it from a closure it was made in (`made_inside`), however deep.

```jac
# expect: E1306 x4
struct Meter {
    has n: int = 0;
}

def keep(f: Callable[[], None]) {
    f();
}

def given_back(m: &mut Meter) -> Callable[[], None] {
    return lambda { m.n += 1; };
}

def listed(m: &mut Meter) -> list[Callable[[], None]] {
    fs: list[Callable[[], None]] = [];
    step = lambda { m.n += 1; };
    fs.append(step);
    return fs;
}

def handed(m: &mut Meter) {
    keep(lambda { m.n += 1; });
}

def made_inside(m: &mut Meter) {
    outer = lambda -> Callable[[], None] {
        return lambda { m.n += 1; };
    };
    outer()();
}
```

A builtin or a function of the standard library that calls what it is given
only before it returns takes it as a `&Callable`, so a closure that carries a
borrow is given to it: the `key` of `sorted`, `min`, `max` and `list.sort`;
`functools.reduce`; the `key` of `bisect`'s functions and of `heapq.nlargest`
and `heapq.nsmallest`; the replacement of `re.sub` and `re.subn` (a
`Pattern`'s too); `threading.Condition.wait_for`; `textwrap.indent`;
`locale.atof`; `contextvars.Context.run`; `difflib.IS_LINE_JUNK`; the
functions `shutil.copytree`, `shutil.rmtree` and `shutil.move` call; the
callback of `ftplib`'s transfers; `smtplib.SMTP.auth`; and the encoder of the
`email.mime` classes. A lazy one (`map`, `filter`, `itertools`' functions,
`heapq.merge`) takes its callable as a `&Callable` too, and its result carries
the borrow on, as an iterator does (below). One that keeps what it is given
(`itertools.repeat`, `itertools.groupby`, `itertools.tee`, a thread, a
handler it registers) takes it by value. In a cpython space the standard
library is CPython's, whose functions take a `Callable` by value.

```jac
struct Meter {
    has n: int = 0;
}

def nearest(m: &Meter, xs: list[int]) -> list[int] {
    return sorted(xs, key=lambda (x: int) -> int { return abs(x - m.n); });
}

with entry {
    print(nearest(Meter(n=10), [3, 12, 8, 20]));
}
```

```output
[12, 8, 3, 20]
```

### Closures over an owner

A closure that captures a place bound `own`, a local or a parameter, borrows
it: it reads the place when it is called, and the value is ended where its
owner ends or is moved. So the closure carries that borrow. While it is held
(in a local, for as long as the local is used; given to a `&Callable`
parameter, for the call; given to a task, written at the `flow` or held in a
local first, until the task is waited for, the local being the task's
meanwhile, so that calling it while the task runs is E1302 where it writes)
the owner is not moved (E1304), and is lent as a `&` of it is, or as a `&mut` of
it where the closure writes the place: writing the owner meanwhile is E1303
for a closure that only reads it and E1302 for one that writes it, and a
`&mut` of it, or a `&` while a closure that writes it is held, is E1302. It
never reaches a place that outlives the owner: returned, stored in a field, a
global or a container that outlives it, or given to a parameter that takes a
`Callable` by value, it is E1306. A task's own `flow` is not such a closure: `flow
consume(a)` moves `a` into the task.

A nested `def` is such a closure: it borrows what a lambda with its body
would, by the same rules, whether it is called by its name, held in another
local, given to a task or called by another nested function. One that calls
another nested function, or captures a local that is given a closure later,
carries what that one carries, whichever is written first; and a nested
generator function's generator holds what the function borrows. A default
argument is read when the function is called, so a function whose default
names the owner (`def step(k: int = s.n)`) borrows it as one whose body
reads it does.

A closure does not give up what it captured. Inside it, moving the owner
(giving it to an `own`, `lin` or unannotated parameter, returning it, `take`
of it, storing it in a container or a field, calling a method of it that
keeps `self`) is E1304 where it is written, whether the closure is called
once or many times: the closure only borrows the owner. A function that is
to consume a value takes it as a parameter.

```jac
obj Spot {
    has x: float = 0.0;
}

def settled(s: own Spot) -> float {
    return s.x * 2.0;
}

def read_through(f: &Callable[[], float]) -> float {
    return f();
}

def run -> str {
    s: own Spot = Spot(x=1.5);
    grow = lambda { s.x += 1.0; };
    grow();
    read = lambda -> float { return s.x; };
    got = f"{read()} {read_through(read)}";
    t = flow read_through(lambda -> float { return s.x * 10.0; });
    sent = wait t;
    return f"{got} {sent} {settled(s)}";
}

with entry {
    print(run());
}
```

```output
2.5 2.5 25.0 5.0
```

```jac
# expect: E1304 x2, E1306
obj Spot {
    has x: float = 0.0;
}

def settled(s: own Spot) -> float {
    return s.x * 2.0;
}

def read_after_the_move -> float {
    s: own Spot = Spot(x=1.5);
    read = lambda -> float { return s.x; };
    settled(s);
    return read();
}

def nested_after_the_move -> float {
    s: own Spot = Spot(x=1.5);
    def read -> float {
        return s.x;
    }
    settled(s);
    return read();
}

def returned -> Callable[[], float] {
    s: own Spot = Spot(x=1.5);
    return lambda -> float { return s.x; };
}
```

### Generators over an owner

A generator holds what its call lends it: a generator function or method
called with `&p` (or on an owner `p`, its receiver lent), and a call through
a function value whose result is a generator or an iterator, holds the loan
of `p` for as long as the generator is used, whatever it yields. A generator
expression that reads an owner borrows it as a closure does. An iterator a
builtin makes of an owner (`iter(xs)`, `enumerate(xs)`, `zip(xs, ys)`,
`map(f, xs)`, `filter(f, xs)`), a generator expression over one
(`(x * 2 for x in xs)`) and a `memoryview(b)` of one borrow it the same way,
as `&xs` would. So while the generator is still used, moving or deleting the
owner is E1304 and writing it E1303 (E1302 for a generator lent `&mut p`),
and the generator never outlives the owner (E1306). A `for` over such a
generator holds its loan for the loop. A generator's body is checked as any
function's: a borrow held across a `yield` stays held, of a struct or a fixed
array as of anything else, and moving its owner meanwhile is E1304.

A generator, a coroutine or a `with` over a struct keeps what holds the struct:
the object whose field it is, or the storage of the list or dict it is an item
of. `for step in shelf.label.steps()` goes on over the same label when the loop
gives `shelf` another object, and a call lent `shelf.label` reads it to its end
even if the call empties the list `shelf` came from.

```jac
obj Spot {
    has x: float = 0.0;
}

def settled(s: own Spot) -> float {
    return s.x * 2.0;
}

def values(s: &Spot) -> Generator[float, None, None] {
    yield s.x;
    yield s.x + 1.0;
}

with entry {
    s: own Spot = Spot(x=1.5);
    g = values(&s);
    first = next(g);
    second = next(g);
    scaled = list(s.x * float(k) for k in range(3));
    print(first, second, scaled, settled(s));
}
```

```output
1.5 2.5 [0.0, 1.5, 3.0] 3.0
```

```jac
# expect: E1304, E1303
obj Spot {
    has x: float = 0.0;
}

def settled(s: own Spot) -> float {
    return s.x * 2.0;
}

def values(s: &Spot) -> Generator[float, None, None] {
    yield s.x;
    yield s.x + 1.0;
}

def moved_while_read -> float {
    s: own Spot = Spot(x=1.5);
    g = values(&s);
    settled(s);
    return next(g);
}

def written_while_read -> float {
    s: own Spot = Spot(x=1.5);
    g = (s.x + float(k) for k in range(2));
    s.x = 4.0;
    return next(g);
}
```

### What a generator yields

A generator holds what its call lends it, so it may yield a value that
carries what its arguments, or a lent receiver, carry, where its items can
carry (a class that carries, or a function): `cursors` below yields structs
that borrow the text it is lent, and `readers` closures over the struct it is
lent. Each item carries what the call was lent, and a `for` loop, `next` or a
comprehension that takes one holds it to the same rule. `yield from` gives on
another iterable's items the same way, only what the generator was lent. A
generator that yields a borrow of its own local, or a closure over its own
owner, by `yield` or by `yield from`, is E1306: the local ends with the
generator, and an item taken from it would outlive it.

A generator may yield the borrows themselves: `Iterator[&T]` gives what it is
lent, and `Iterator[&mut T]` gives [places](#a-borrow-of-a-place). A loop's
name is then the borrow, and a name assigned from `next` a value, unless it is
declared `&T`, as with [an item of a list](#a-borrow-as-an-item):

```jac
struct Bird {
    has n: int = 0;
}

def past(birds: &list[Bird], least: int) -> Iterator[&Bird] {
    for bird in &birds {
        if bird.n > least {
            yield bird;
        }
    }
}

def places(birds: &mut list[Bird]) -> Iterator[&mut Bird] {
    for bird in &mut birds {
        yield bird;
    }
}

with entry {
    birds = [Bird(n=1), Bird(n=2), Bird(n=3)];
    for bird in places(&mut birds) {
        bird = Bird(n=bird.n * 10);  # stores in the list
    }
    first: &Bird = next(past(&birds, 10));  # the borrow
    print(first.n, [bird.n for bird in past(&birds, 0)]);
    odd: Iterator[&Bird] = (bird for bird in &birds if bird.n != 20);
    print(sum([bird.n for bird in odd]));
}
```

```output
20 [10, 20, 30]
40
```

A generator expression and `iter(&birds)` give borrows where an iterator of
borrows is declared, and values elsewhere. What `yield from` gives on is copied
where the generator yields values. An `AsyncIterator` of borrows is E5090.

```jac
struct Cursor {
    has src: &str;
    has pos: int = 0;
}

def cursors(text: &str) -> Iterator[Cursor] {
    for k in range(len(text)) {
        yield Cursor(src=text, pos=k);
    }
}

def again(text: &str) -> Iterator[Cursor] {
    yield from cursors(text);
}

struct Meter {
    has n: int = 0;
}

def readers(m: &Meter) -> Iterator[Callable[[], int]] {
    yield lambda -> int { return m.n; };
    yield lambda -> int { return m.n * 10; };
}

with entry {
    text = "abc";
    print([c.src[c.pos] for c in cursors(&text)], [c.pos for c in again(&text)]);
    m = Meter(n=4);
    print([f() for f in readers(&m)]);
}
```

```output
['a', 'b', 'c'] [0, 1, 2]
[4, 40]
```

```jac
# expect: E1306 x3
obj Buf {
    has n: int = 0;
}

struct Lens {
    has b: &Buf;
}

glob kept: list[Lens] = [];

def lenses(b: &Buf) -> Iterator[Lens] {
    yield Lens(b=b);
}

def kept_by_a_loop(b: &Buf) {
    for l in lenses(b) {
        kept.append(l);
    }
}

def of_its_own -> Iterator[Lens] {
    a: own Buf = Buf(n=2);
    yield Lens(b=&a);
}

def of_its_own_given_on -> Iterator[Lens] {
    a: own Buf = Buf(n=2);
    yield from (Lens(b=&a) for _ in range(2));
}
```

### A method that keeps its receiver

A receiver with no ownership written is taken as the method's body uses
`self`: read, written, or kept. A method keeps `self` when it returns it (or
something it makes that holds it: a tuple, a list, an object), stores it in a
global, a field or a container that outlives the call, gives it to a
parameter that keeps what it is given, captures it in a closure or a
generator that outlives the call, or calls a method of `self` that keeps it.
Called on an owner, such a method takes the owner as a parameter with no
ownership written takes one: into managed storage, so the call is the owner's
last use, and reading the owner after it is E1301. Called on a managed object,
it shares the object, as any method does. A method called through an
interface keeps its receiver, since its body is not known. A receiver declared
`&` or `&mut` is lent for the call, and its body may not keep it (E1306).

```jac
obj Meter {
    has n: int = 0;

    def me -> Meter {
        return self;
    }

    def reader -> Callable[[], int] {
        return lambda -> int { return self.n; };
    }

    def peek(self: &Meter) -> int {
        return self.n;
    }
}

with entry {
    a = Meter(n=1);
    b = a.me();
    b.n += 1;
    m: own Meter = Meter(n=3);
    seen = m.peek() + m.peek();
    r = m.reader();
    print(a.n, seen, r());
}
```

```output
2 6 3
```

```jac
# expect: E1301, E1306
obj Meter {
    has n: int = 0;

    def me -> Meter {
        return self;
    }

    def lent_back(self: &Meter) -> Meter {
        return self;
    }
}

def read_after_kept -> int {
    m: own Meter = Meter(n=3);
    kept = m.me();
    return m.n + kept.n;
}
```

### Iterators over a borrowed struct

An iterator made from a borrowed struct carries the borrow, as a closure
does: a generator expression that names it, the generator a `yield` function
makes when it is lent the struct (a `&` or `&mut` parameter, or a struct's
`self`), and the result of a lazy builtin over either. A generator lent a
struct has the struct, not a copy: `counted` below changes the `Meter` the
caller lent, and the struct's own generator `raised` changes the struct it is
called on.

The iterator is consumed where it stands: by a `for`, a comprehension, a
builtin that takes its iterable only for the call (`list`, `tuple`, `set`,
`dict`, `frozenset`, `sum`, `min`, `max`, `any`, `all`, `sorted`, `len`,
`next`, `bytes`, `bytearray`, `str.join`, `bytes.join`, `list.extend`,
`set.update` and `set`'s other operations, `dict.update`), unpacking
(`f(*it)`), and a function that takes its iterable as `&`, as
`summed_in` does. A lazy builtin (`map`, `filter`, `enumerate`, `zip`,
`reversed`, `iter`) gives an iterator that carries what its arguments carry,
and so does a function of the standard library that is lazy (`itertools`'
functions, `heapq.merge`, `codecs.iterencode`), which takes its iterable and
its callable as `&` and is a generator or declares its result `&Iterator[T]`.
A function that consumes its iterable before it returns takes it as `&`:
`statistics`' functions, `functools.reduce`, `heapq.nlargest`,
`collections.Counter` and `deque`, `random.choice`, `fnmatch.filter`,
`shlex.join`, a file's `writelines` and their like.

```jac
struct Meter {
    has n: int = 0;

    def raised(xs: list[int]) -> Generator[int, None, None] {
        for x in xs {
            self.n += x;
            yield self.n;
        }
    }
}

def counted(m: &mut Meter, xs: list[int]) -> Generator[int, None, None] {
    for x in xs {
        m.n += 1;
        yield x + m.n;
    }
}

def summed_in(xs: &Iterable[int]) -> int {
    t = 0;
    for x in xs {
        t += x;
    }
    return t;
}

def offsets(m: &Meter, xs: list[int]) -> str {
    near = sorted(abs(x - m.n) for x in xs);
    scaled = list(map(lambda (x: int) -> int { return x * m.n; }, xs));
    return f"{near} {scaled} {summed_in(x + m.n for x in xs)}";
}

with entry {
    m = Meter(n=10);
    print(offsets(m, [3, 12, 8]));
    print(list(counted(&mut m, [1, 2])), m.n);
    print(list(m.raised([1, 2])), m.n);
}
```

```output
[2, 2, 7] [30, 120, 80] 53
[12, 14] 12
[13, 15] 15
```

The iterator lives no longer than the borrow: returned, stored in a field, a
global or a container that outlives it, given to a parameter that takes it by
value, or yielded by another iterator, it is E1306. An iterator of carriers is itself a
carrier: a generator expression that yields closures carrying the borrow is
accepted where it is consumed, and `list(...)` of it (or `tuple`, `set`,
`frozenset`, `sorted`) is a list that carries the borrow, held in a local and
refused where it would escape. An item that a `for` loop, `next`, a
comprehension, an unpacking or a `match` takes from an iterable that carries,
and whose type can carry a borrow (a class that carries, or a function),
carries what the iterable carries: kept past what it borrows it is E1306, and
read after its owner is moved, E1304. So does a list, set or dict
comprehension of such items. For example, `items: list[&Buffer] = [buffers[i]
for i in range(n)];` keeps the owner borrowed when `buffers[i]` returns a
reference. This also applies to references stored as dictionary keys or
values and set members. An item whose type cannot carry (a number, a text,
an `any`) carries nothing, and neither does a comprehension of them.

```jac
struct Meter {
    has n: int = 0;
}

def stepped(m: &mut Meter, xs: list[int]) -> int {
    steps = list(lambda { m.n += 1; } for _ in xs);
    for step in steps {
        step();
    }
    return len(steps);
}

with entry {
    m = Meter();
    print(stepped(&mut m, [1, 2, 3]), m.n);
}
```

```output
3 3
```

```jac
# expect: E1306 x4
struct Meter {
    has n: int = 0;
}

glob kept: list[Iterator[int]] = [];

def keep(it: Iterator[int]) -> int {
    return len(list(it));
}

def given_back(m: &Meter, xs: list[int]) -> Iterator[int] {
    return (x + m.n for x in xs);
}

def stored(m: &Meter, xs: list[int]) {
    kept.append(map(lambda (x: int) -> int { return x + m.n; }, xs));
}

def handed(m: &Meter, xs: list[int]) -> int {
    return keep(x + m.n for x in xs);
}

def listed(m: &mut Meter, xs: list[int]) -> list[Callable[[], None]] {
    return list(lambda { m.n += 1; } for _ in xs);
}
```

### A struct that holds a borrow

A struct's field may be a borrow: `has src: &str;`. The field's type shows
it, and the struct then carries what the field borrows. It is made from what
it is lent (`Cursor(src=&text)`, or `Cursor(src=text)` of a `text` that is
itself a `&` parameter), its fields are read and its methods called as any
struct's, and a copy carries the same borrow.

If the field borrows a struct, reading it through a borrow reaches the
original struct. Reading it by value makes a copy. The same rule applies
to a generic field once its type parameter is known.

```jac
struct Meter {
    has n: int;
}

struct Reading[T] {
    has item: &T;
}

def projected[T](v: &T) -> &T {
    r = Reading[T](item=v);
    return r.item;
}

with entry {
    m = Meter(n=11);
    a: &Meter = projected[Meter](&m);
    print(a.n);
}
```

Here `r.item` lends the caller's meter. Returning `&r` would lend a local
and is refused (E1306). A shared borrow permits reading the meter. Assigning
`r.item.n` is E1320, calling a method that changes the meter is E1318, and
lending it as `&mut` is E1331. Assigning `r.item = &another;` on a writable
`r` changes which meter it borrows. Every source a value borrows must live
until its last use, including a borrow held in a later field or stored
through another name for the same object.

A borrow of a pointer, `&ptr[T]`, lends the address: the pointer is held to its owner's
loan, and what it points at may be written, whether the pointer is a parameter, a local
that a call's result is bound to, or a field. A pointer inside a struct that is itself lent by `&` is
read only, with all the struct reaches: with `room: &Room`, `room.at[0] = v` is E1320.

A field may borrow a pointer, `has base: &ptr[T];`, so that a struct over memory another
value owns is held to that value's loan. A static function takes the owner beside the
pointer and returns the struct, which then carries both loans:

```jac
struct Window[T] {
    has base: &ptr[T],
        count: int;

    static def over[V](base: &ptr[T], count: int, owner: &mut V) -> Window[T];
    def fill(item: T);
}

impl Window.over[V](base: &ptr[T], count: int, owner: &mut V) -> Window[T] {
    return Window[T](base, count);
}

impl Window.fill(item: T) {
    for i in range(self.count) {
        unsafe {
            self.base[i] = item;
        }
    }
}

with entry {
    row = array[i32, 3](1, 2, 3);
    Window[i32].over(ptr[i32](addressof(row)), 2, &mut row).fill(i32(9));
    print(row[0], row[1], row[2]);
}
```

```output
9 9 3
```

Returning a window of a local array is E1306, and reading `row` while a window of it is still
used is E1302.

A field that borrows has no default, since there is nothing to borrow.
Omitting the argument in `Cursor()` is E1050. An object field borrowing
a struct must also be given a place to borrow. A default such as
`has item: &Meter = Meter(n=1);` is E1323. So is a generator or a function made
where the field is given it (`Steps(items=(i * 2 for i in xs))`, a lambda, or a
call that gives either), itself or through a call whose result holds it: it ends
with its statement. Bind it to a local first, or return the generator itself,
as `&Iterator[T]`. Arrays require plain data and
cannot hold structs that borrow (E1420).

A field may borrow to change (`has b: &mut P;`), in a struct or an object, and
what is written through it is written where it points. A value assigned to a
`&mut` field of a struct type goes where the field points, as one assigned to
a `&mut` local does; a borrow assigned to it (`l.b = &mut q`) points it
elsewhere. In a constructor `self.b = given` gives the field its borrow.

```jac
struct P {
    has n: int;
}

struct Lens {
    has b: &mut P;
}

with entry {
    p = P(1);
    q = P(2);
    l = Lens(&mut p);
    l.b.n = 5;
    l.b = P(7);
    print(l.b.n);
    l.b = &mut q;
    l.b = P(9);
    print(p.n, q.n);
}
```

```output
7
7 9
```

An object is one place its names share, so a field that borrows an object
only takes borrows: a fresh object, which ends with its statement, is E1323
where the object that borrows it is kept.
A copy of a struct with a `&mut` field borrows from the struct it was copied
from: `m = l; m.b.n = 1; l.b.n = 2;` is accepted, and using `l` while `m` is
used later is E1302, as is one struct put twice in a list or another struct
(`[l, l]`).
A struct whose fields borrow only with `&` may be copied freely: given to
another struct's field or put into a tuple or a list, the copy borrows what the
struct does and not the name it came from. After `walk = Walk(reader=reader);`,
`reader` may be given another value while `walk` is used.

A place that would hold a borrow of a struct as a copy of the value, where a
write through it would change the copy, is not built yet (E5090): a `&mut` of
a struct as a list's, a set's or a dict's item or a tuple's item, and a `&` or
`&mut` of one in a union or an optional, or in an `any`. Nor is a struct's
field that borrows a function (`has f: &Callable[[], int];`): a struct holds a function as a
[C function pointer](structs.md#c-function-pointers), and not as the closure it would be lent
(E5090); an object's field may (`obj Keeps { has f: &Callable[[], int]; }`). Natively and on wasm32 the field is the
reference it was lent, which no memory model counts; in a node and a cpython
space a struct is an object and the field holds the object it was lent. The
same programs are accepted and refused on every host, and print the same.

```jac
struct Cursor {
    has src: &str;
    has pos: int = 0;

    def peek -> str {
        return self.src[self.pos];
    }

    def step {
        self.pos += 1;
    }
}

struct Span {
    has start: Cursor;
    has end: Cursor;
}

def cursor_of(text: &str) -> Cursor {
    return Cursor(src=text);
}

def rest(c: Cursor) -> str {
    out = "";
    while c.pos < len(c.src) {
        out += c.peek();
        c.step();
    }
    return out;
}

with entry {
    text = "hello";
    c = cursor_of(&text);
    c.step();
    d = c;
    d.step();
    s = Span(start=c, end=d);
    print(c.peek(), d.peek(), rest(c), c.pos, s.end.pos);
}
```

```output
e l ello 1 2
```

A text a borrow field is given is lent, as an object is
([above](#borrows)): `words` makes a struct over a text made in each turn of
its loop and uses it there, and `fixed` returns one made of a literal, which
carries nothing.

```jac
struct Cursor {
    has src: &str;
    has pos: int = 0;
}

def words(n: int) -> list[str] {
    out: list[str] = [];
    for k in range(n) {
        word = "ab" * (k + 1);
        c = Cursor(src=&word);
        out.append(c.src);
    }
    return out;
}

def fixed -> Cursor {
    return Cursor(src="abc");
}

glob shown: str = "cd" * 2;

def through_a_local -> str {
    t = shown;
    c = Cursor(src=&t);
    shown = "x";
    return c.src;
}

with entry {
    print(words(3), fixed().src, through_a_local());
}
```

```output
['ab', 'abab', 'ababab'] abc cdcd
```

```jac
# expect: E1306, E1303, E1323 x2
struct Cursor {
    has src: &str;
}

glob shown: str = "ab" * 2;

def returned(n: int) -> Cursor {
    text = "ab" * n;
    return Cursor(src=&text);
}

def grown(n: int) -> str {
    text = "ab" * n;
    c = Cursor(src=&text);
    text += "x";
    return c.src;
}

def temporary(n: int) -> str {
    c = Cursor(src=&("ab" * n));
    return c.src;
}

def from_a_global -> str {
    c = Cursor(src=&shown);
    return c.src;
}
```

A list, a dict, a tuple or an optional of such structs carries what its
items carry, under the same rule: `cs: list[Cursor]` is held in a local,
grown, iterated and lent, and a function lent `text` returns
`[Cursor(src=text)]` as a `list[Cursor]`; extending a global list with it, or
putting one in a global dict or tuple, is E1306. A container of bare borrows is a type
of its own: `list[&Buf]`, `dict[str, &Buf]`, `set[&Buf]` and `tuple[&Buf, int]` hold borrows, and
carry what they borrow as a struct with a borrow field does. `xs: list[&Buf] = [a, b]` of `&`
parameters, a field `bufs: list[&Buf]` grown by a callee lent the owner, and a local list grown
and walked are each held no longer than their lenders (E1304 where the owner ends first, E1306
where the list is returned or kept past it). An item read from one is the value it borrows
(`xs[0].n`, `for b in xs`). A display takes the declared type: `ds: dict[str, &Buf] = {"a": p}`
and `ss: set[&Tag] = {p}` hold borrows as `xs: list[&Buf] = [p]` does, and with no type declared
`{"a": &p}` and `[&p]` do too. A `list[Buf]` is given or assigned where a `list[&Buf]` is declared
(its values are lent); a `list[&Buf]` given or assigned where a `list[Buf]` is declared is
E1306. A generic over each is two instances (`first(xs)` is `first[&Buf]`).

What it borrows bounds where it goes, as for any borrow: the owner is not
moved or changed while it is used (E1304, E1302, E1303), and it is not kept
past what it borrows (E1306).

```jac
# expect: E1306 x4, E1304
obj Buf {
    has n: int = 0;
}

struct Lens {
    has b: &Buf;
}

obj Shelf {
    has lens: Lens | None = None;
}

glob kept: list[Lens] = [];

def finish(b: own Buf) {
    print(b.n);
}

def stored(b: &Buf) {
    kept.append(Lens(b=b));
}

def shelved(s: Shelf, b: &Buf) {
    s.lens = Lens(b=b);
}

def leaves_a_local(s: Shelf) {
    b: own Buf = Buf(n=1);
    shelved(s, &b);
}

def returned -> Lens {
    b: own Buf = Buf(n=1);
    return Lens(b=&b);
}

def given(l: Lens) {
    kept.append(l);
}

def moved_while_held {
    b: own Buf = Buf(n=1);
    l = Lens(b=&b);
    finish(b);
    print(l.b.n);
}
```

### A borrow as an item

The item of a list, a dict's values, a set, a `frozenset` or a tuple may be
declared `&T`, as a field may. The container then holds what it is lent, and
no copy of it. An item given by name is lent as one given by `&` is.

```jac
struct Bird {
    has n: int = 0,
        name: str = "";
}

def loudest(birds: list[&Bird]) -> &Bird {
    found: &Bird = birds[0];
    for bird in birds {
        if bird.n > found.n {
            found = &bird;
        }
    }
    return found;
}

def beside(bird: &Bird) -> tuple[&Bird, int] {
    return (bird, bird.n);
}

with entry {
    (wren, crow) = (Bird(n=2, name="wren"), Bird(n=9, name="crow"));
    birds: list[&Bird] = [&wren];
    birds.append(&crow);
    print(loudest(birds).name, len(birds));
    by_name: dict[str, &Bird] = {"wren": &wren};
    print(by_name["wren"].n);
    (seen, n) = beside(&crow);
    print(seen.name, n);
    for bird in birds {
        print(bird.name);  # bird is the borrow the list holds
    }
    copied = birds[0];  # a Bird of its own
    kept: &Bird = birds[0];  # the borrow the list holds
    print(kept.n);
    wren.n = 5;
    print(copied.n, wren.n);
}
```

```output
crow 2
2
crow 9
wren
crow
2
2 5
```

- **A name that a loop, a comprehension, an unpacking or a `match` binds is the
  borrow; an assigned name is a value.** `for bird in birds` and `(seen, n) =
  beside(&crow)` copy nothing, and what they bind is read and not written: a
  store through it is E1320, and an assignment to it E1331. `copied = birds[0]`
  copies the struct, as `copied = holder.bird` does where `bird` is a field
  declared `&Bird`. Declare the name `&Bird` to keep the borrow.
- **The container borrows what its items borrow** until its last use.
  `wren.n = 5` while `birds` is used later is E1303, `return birds` where
  `wren` is a local is E1306, and so is keeping `&wren` in a list that the
  caller lent. `append`, `insert`, `extend`, `+=`, `|`, `setdefault` and
  `birds[0] = &wren` add what they are given, and nothing takes a borrow away
  again: not `pop`, `clear` or `del`. What is taken out of the container
  (`next`, `pop`, `max`, a slice, `list(birds)`) borrows as the container does,
  and so does what `*` or `**` takes: `[*birds]`, `(first, *others) = birds`, and
  what a call keeps of `f(*birds)`.
- `list[Bird]` and `list[&Bird]` are two types, and neither is given where the
  other is taken (E1001). A literal without a declared type holds what its items
  are written as: `birds = [&wren, &crow]` is a `list[&Bird]`, `(&wren, 1)` a
  `tuple[&Bird, int]`, and `[wren, crow]` holds copies. A borrow beside a value,
  `[&wren, crow]`, is E5090.
- Items compare, hash and print as the values they borrow do.
- A value made in place is an item until its statement ends:
  `loudest([&Bird(n=1), &crow]).n` is accepted, and a list with a name that
  holds one is E1323.
- `&T` of an object, a list, a text or a number is the value itself, held as an
  item of type `T` is: a copy of the container, or a name for the item, goes on
  holding the object. An object that ends with its scope (an `own` or `lin` local)
  is not kept by what holds it, so what was read out of the container borrows it
  still: with `wren: own Wren` and `birds = [&wren]`, `return [birds[0]]` is E1306,
  as is storing `birds[0]` where the caller or a global keeps it, and moving `wren`
  while a list made from `birds` is used later is E1304.
- An item may be [absent](#a-borrow-that-may-be-absent): `list[&Bird | None]`,
  `dict[str, &mut int | None]`.
- **What picks or passes on a list's items gives borrows of them** where a borrow is
  asked for by a declared type, a parameter or a result: `max`, `min`, `next`, `sorted`,
  `list`, `iter`, `reversed`, `filter`, `enumerate` and `zip`. With `birds: list[Bird]`,
  `best: &Bird = max(birds, key=size)` and `few: list[&Bird] = sorted(&birds, key=size)`
  hold birds of the list, which is not changed while they are used (E1303). Without the
  `&Bird` they hold copies. `max` and `next` give a `&Bird | None` with `None` as their
  default. A loop over `enumerate(&birds)` or `zip(&birds, &names)` lends each item, as
  one over `&birds` does.

#### A borrow as a type argument

A type parameter stands for a borrow where the call's type arguments say `&T`, and an
iterator, a generator and an `Iterable` give borrows where their item is declared `&T`:

```jac
struct Bird {
    has n: int = 0,
        name: str = "";
}

struct Nest[T] {
    has holds: T;
}

def first[T](items: Iterable[T], other: T) -> T {
    for item in items {
        return item;
    }
    return other;
}

def loud(birds: &list[Bird]) -> Iterator[&Bird] {
    for bird in &birds {
        if bird.n > 3 {
            yield &bird;
        }
    }
}

def names(birds: Iterable[&Bird]) -> str {
    return " ".join([bird.name for bird in birds]);
}

with entry {
    birds = [Bird(n=2, name="wren"), Bird(n=9, name="crow"), Bird(n=5, name="jay")];
    print(names(loud(&birds)), names([&birds[0]]));
    nest = Nest[&Bird](&birds[1]);
    print(nest.holds.name);
    print(first[&Bird](loud(&birds), &birds[0]).name);
}
```

```output
crow jay wren
crow
crow
```

- The struct, the list or the generator that is made borrows what the argument does, until its
  last use.
- A `&Bird` conforms to every interface `Bird` does, so `[T: Named]` takes `&Bird` where it
  takes `Bird`.
- The type argument is written: `first[&Bird](...)`. A call that leaves it out infers the value's
  type, `Bird`.

#### A place as an item

An item declared `&mut T` is [a place](#a-borrow-of-a-place), for every `T`, as a
field declared `&mut T` is:

```jac
def raised(places: list[&mut int], by_much: int) {
    for n in places {
        n += by_much;
    }
}

with entry {
    (low, high, other) = (1, 10, 5);
    places: list[&mut int] = [&mut low, &mut high];
    places[0] = 2;  # stores in `low`
    places[1] = &mut other;  # points the item at another place
    raised(places, 100);
    first = places[0];  # an int
    kept: &mut int = places[0];  # the place
    kept = 0;
    print(first, low, high, other);
    row = [5, 6];
    by_name: dict[str, &mut int] = {"low": &mut low, "last": &mut row[-1]};
    by_name["low"] += 7;
    by_name["last"] = 60;
    print(low, row);
}
```

```output
102 0 10 105
7 [5, 60]
```

- A read of the item reads the place, and a store, `+=` among them, stores in it.
  Only an item that is assigned a borrow (`places[1] = &mut other`, or a call that gives
  one) is pointed at another place.
- The name that a loop, a comprehension, an unpacking or a `match` binds is the place:
  `n += by_much` stores in what the list was lent. `first = places[0]` is a value.
  A loop's name can't be a variable that holds a value already (E1452).
- One place is lent to one item at a time: `[&mut n, &mut n]` is E1302, and so is a
  copy of the list used beside it. A place of a local that a returned list holds is E1306.
- A set's item and a dict's key have no place to keep (E5090).
- A CPython or JavaScript space has no place of a number, so there `list[&mut int]`
  is E1330. An item of an object is the object, and storing another through it is E5090.

### Views

An object with a borrow field (`has position: &Position`) is a view. It
carries what the field borrows, under the same rule, and is never bound
`own` (E1315), unless it also owns a value whose end runs code: then an
`own` local of it ends where its block ends, in the order of the block's
`own` locals, and that end is a use of what it borrows, so its lender moved
or deleted before the block's end is E1304.

```jac
obj Position {
    has x: float = 0.0;
}

obj RenderView {
    has position: &Position;
}

def open_view(p: &Position) -> RenderView {
    return RenderView(position=p);
}

def settle_at(p: own Position) -> float {
    return p.x * 4.0;
}

with entry {
    p: own Position = Position(x=1.5);
    v = open_view(&p);
    views: list[RenderView] = [RenderView(position=&p)];
    print(v.position.x, len(views));
    print(settle_at(p));
}
```

```output
1.5 1
6.0
```

## Owned fields and containers

- **A field may own its value**: `has next: own Cell | None`. A function that
  owns the object moves the value out by naming the field where an owner is
  taken: `return p.left;`, `finish(p.left)`, `kept: own Buffer = p.left`. The
  object's other fields stay, are read as before, and end with the object where
  the function's scope ends, on every path. The moved field, what it holds, and
  the object as a whole are E1301 after it, until the field is assigned again.
  [Moving a field out of its owner](#moving-a-field-out-of-its-owner) has an
  example.
- **Elsewhere a value leaves an owned field by `take(place)`**, which gives the
  value and leaves `None` there. That is every object the function does not own
  (a `&` or `&mut` parameter, a managed value, an owner a closure captured), and
  an object whose class has a `__del__`, inherits one, or has a subclass with
  one: its `__del__` would read the field (E1316 without `take`).
- **`take(place, value)` gives what the place held and leaves `value` there.**
  The place is anything `place = value` can store in: a local, a field, a
  property (read by its getter, then stored by its setter), a global, an item
  of a `list`, an `array` or a `ptr`, a name that is a `&mut T`, or what a
  call's `-> &mut T` lends. It needs no `None`, so an `int`, a `str`
  or a struct is taken as an object is. The parts of the place are evaluated
  first, each once, then `value`; then the old value leaves and the new one is
  stored, so a `value` that raises leaves the place as it was. The result owns
  what the place owned, and `value` is given to the place as an assignment
  gives it: an `own` place takes an owner. The store is refused where the
  assignment would be. [Replacing a value](#replacing-a-value) has an example.
- **Two places are exchanged by `swap(&mut a, &mut b)`.** They must agree in
  type and ownership, but one may be a `T | None` and the other a `T`: each then
  takes what the other held, as an assignment would. Where the first is None,
  storing it in a `list[int]`, a `str` or a struct raises `TypeError` and leaves
  both as they were, so test it first: `if c.next is not None { swap(&mut
  c.next, &mut spare); }`.
  In native code and WebAssembly a `&mut` parameter is the caller's place, so
  `swap(&mut a, &mut b)` of two of them exchanges what the caller's places hold.
  In a Python or Node space one that is a list, a dict or an object is a name of
  the caller's value, and exchanging it is E1319: exchange the fields or locals.
  In a generic function or a generic struct's
  method that gives an owner back (`-> own T`), that place owns its value, so
  it is exchanged with an `own` local: `kept: own T = other; swap(&mut place,
  &mut kept); return kept;`. A call lent a managed value leaves the marks out,
  as one given a managed value does
  ([An owner of a struct](ownership.md#an-owner-of-a-struct)).
  Both operations evaluate each field receiver once, in source order.
  If your module defines its own `swap`, use
  `import from jaclang.ownership { swap as exchange }` and call
  `exchange(&mut a, &mut b)` with the same type and ownership checks.
  The place `take` empties must be able to hold
  `None`: `take(c.v)` of an `int` field is E1319.
- **A name with no annotation shares what an owned place holds**: after
  `old = car.engine`, assigning `car.engine` again, taking or clearing it, or
  ending `car` ends the engine only once `old` is no longer read, and its
  `__del__` runs then. So does a name given an owned item, value or part of a
  tuple. With no such name, the value ends where its place lets it go.
- **A container may own its elements**: `list[own T]`, `dict[str, own T]`.
  Overwriting an entry nothing else shares drops the old value at once, `pop` moves one out,
  and the rest drop with the container. On native targets the remaining
  elements drop from the last slot to the first, including when a generic
  field holds the collection. Each element releases its own fields before
  the next element drops. Reading an element leaves it in its slot, so
  moving it into another owner requires removing it first (E1317).
- **An owned container's items drop with it**: `xs: own list[Buf]` drops
  each `Buf` it holds where `xs` is dropped, and an owned object's fields go
  with it the same way, unless something else still holds them.
- **A field or a local with no ownership annotation is a managed place**, as
  a managed container's item is: storing an owner there seals it into managed
  storage, from where it is counted, as any managed value is, and dropped when
  its last reference goes. So is a value whose drop runs code (a Rust
  `HashSet`, a C++ `std::vector`): such a field or local need not be `own`,
  and an `own` binding does not take it back out of one, nor out of a call
  that may give one's value (E1637). `o.f = None`
  ends the field's value at once ([Ownership](ownership.md#values-whose-drop-runs-code-dropped-where-their-scope-ends)).
- A [packed list](packed-lists.md) of structs or narrow numbers stores each
  element inline. If `P` names a struct, write `list[P]`. Writing `list[own P]`
  gives E1521, unless `P` holds a value whose drop runs code
  ([An owner of a struct](ownership.md#an-owner-of-a-struct)). A generic
  `list[own T]` can take either kind of list. For example, `items.pop()` moves
  out an owned class instance when `T` is a class and returns the stored value
  when `T` is a struct.

```jac
obj Cell {
    has v: int = 0,
        next: own Cell | None = None;
}

obj Stack {
    has head: own Cell | None = None;
}

def push(s: &mut Stack, v: int) {
    s.head = Cell(v=v, next=take(s.head));
}

def values(s: &Stack) -> list[int] {
    out: list[int] = [];
    cur: &Cell | None = &s.head;
    while cur is not None {
        out.append(cur.v);
        cur = &cur.next;
    }
    return out;
}

with entry {
    s: own Stack = Stack();
    for i in range(4) {
        push(&mut s, i);
    }
    t: own Stack = Stack();
    push(&mut t, 9);
    swap(&mut s.head, &mut t.head);
    print(values(&s), values(&t));
}
```

```output
[9] [3, 2, 1, 0]
```

`take` and `swap` work on any place, owned or not: `take(o.item)` of an
optional field, `swap(&mut p.a, &mut p.b)` of two fields,
`swap(&mut x, &mut y)` of two locals.

### Replacing a value

```jac
import from jaclang.ownership { take }

obj Part {
    has n: int;
}

obj Machine {
    has part: own Part,
        log: list[str] = [],
        turns: int = 0;

    def refit(self: &mut Self, part: own Part) -> own Part {
        self.log.append(f"turn {take(self.turns, self.turns + 1)}");
        return take(self.part, part);
    }
}

def replace[T](at: &mut T, value: T) -> T {
    return take(at, value);
}

with entry {
    m: own Machine = Machine(part=Part(n=1));
    old: own Part = m.refit(Part(n=2));
    print(old.n, m.part.n, m.turns);
    print(replace(&mut m.log, []), m.log);
    row = [1, 2, 3];
    print(take(row[1], 20), row);
}
```

```output
1 2 1
['turn 0'] []
2 [1, 20, 3]
```

In a method of a struct or a sum, `self: &mut Self` is a place too:
`take(self, value)` gives what the receiver held and leaves `value` there.

### Moving a field out of its owner

```jac
obj Buffer {
    has n: int = 0;

    def __del__ {
        print("freed", self.n);
    }
}

obj Pair {
    has left: own Buffer,
        right: own Buffer;

    def into_left(self: own Pair) -> own Buffer {
        return self.left;
    }
}

def finish(b: own Buffer) {
    print("finished", b.n);
}

def one_of(p: own Pair, left: bool) {
    if left {
        finish(p.left);
    }
    print("right", p.right.n);
}

with entry {
    kept: own Buffer = Pair(left=Buffer(n=1), right=Buffer(n=2)).into_left();
    print("kept", kept.n);
    one_of(Pair(left=Buffer(n=3), right=Buffer(n=4)), True);
}
```

```output
freed 2
kept 1
finished 3
freed 3
right 4
freed 4
freed 1
```

`into_left` owns the `Pair`, so its `left` leaves and only `right` ends with
it. `one_of` moves `left` on one path: whichever path runs, each `Buffer` ends
once.

## What is rejected

```jac
# expect: E1302 x5, E1304 x2, E1306 x4, E1316, E1318, E1319, E1320, E1321, E1322, E1328
obj Buffer {
    has n: int = 0;
}

obj Pair {
    has inner: own Buffer = Buffer();
}

obj Link {
    has v: int = 0,
        next: Link | None = None;
}

def finish(b: own Buffer) {
    print(b.n);
}

def bump(b: &mut Buffer) {
    b.n += 1;
}

def two_mutable {
    a: own Buffer = Buffer();
    e1: &mut Buffer = &mut a;
    e2: &mut Buffer = &mut a;
    print(e1.n, e2.n);
}

def lent_mutably_while_shared {
    a: own Buffer = Buffer();
    r = &a;
    bump(&mut a);
    print(r.n);
}

def lend_back(b: &Buffer) -> &Buffer {
    return b;
}

def lent_mutably_after_a_join(flag: bool) {
    a: own Buffer = Buffer();
    b: own Buffer = Buffer();
    if flag {
        r = lend_back(&a);
    } else {
        r = lend_back(&b);
    }
    bump(&mut a);
    print(r.n);
}

def lent_mutably_while_an_earlier_turn_holds {
    a: own Buffer = Buffer();
    b: own Buffer = Buffer();
    r = lend_back(&a);
    for i in range(2) {
        bump(&mut b);
        print(r.n);
        r = lend_back(&b);
    }
}

def moved_while_borrowed {
    a: own Buffer = Buffer();
    r = &a;
    finish(a);
    print(r.n);
}

def both(r: &Buffer, m: &mut Buffer) {
    m.n = r.n + 1;
}

def lent_twice_in_one_call {
    a: own Buffer = Buffer();
    both(&a, &mut a);
}

def deleted_while_borrowed {
    a: own Buffer = Buffer();
    r = &a;
    del a;
    print(r.n);
}

def borrow_returned -> Buffer {
    a: own Buffer = Buffer();
    v: &Buffer = &a;
    return v;
}

def returned_through_a_call -> Buffer {
    a: own Buffer = Buffer();
    return lend_back(&a);
}

glob held: list[Buffer] = [];

def lent_kept(b: &Buffer) {
    held.append(b);
}

def field_moved(p: &Pair) -> own Buffer {
    b: own Buffer = p.inner;
    return b;
}

def from_managed -> Link | None {
    head = Link(v=1);
    cur: &Link | None = &head.next;
    return cur;
}

def shared_to_mut {
    a: own Buffer = Buffer();
    bump(&a);
}

obj Counter {
    has n: int = 0;

    def inc {
        self.n += 1;
    }
}

def unlink(l: Link) {
    l.next = None;
}

def bumped(c: &Counter) {
    c.inc();
}

def taken(l: &mut Link) {
    v = take(l.v);
    print(v);
}

def assigned(l: &Link) {
    l.v = 3;
}

def cut(head: Link) -> Link | None {
    cur: &Link | None = &head.next;
    head.next = None;
    return cur;
}

def cut_by_call(head: Link, other: Link) -> Link | None {
    cur: &Link | None = &head.next;
    unlink(other);
    return cur;
}
```

| Code | Meaning |
|---|---|
| E1302 | A second mutable borrow while one is live (made on any path that reaches it), a read of what a live `&mut` borrow lends other than through it, or a change to what a `&mut` loop lends. |
| E1303 | The owner is changed while a shared borrow of it is live. |
| E1304 | A borrow is used after its owner went out of scope, was moved or was deleted. |
| E1306 | A value that carries a borrow reaches a place that outlives what it borrows: returned or yielded (but what it was lent, from a function whose result or items carry), stored outside its function's locals, or given to a parameter that may keep it. |
| E1315 | A view that owns nothing whose end runs code is bound `own`. |
| E1316 | An owned field of an object the function does not own, or whose class has a `__del__`, is moved out without `take()`. |
| E1317 | An owned container element is moved into another owner in place. |
| E1318 | A method that changes its object, by its declaration or its body, is called through a shared borrow. |
| E1319 | `take(place)` of a place that cannot hold `None`, or `take` of what is no place. |
| E1320 | A field is assigned through a shared borrow. |
| E1321 | A field is written while a borrow reads through it. |
| E1322 | A call may write a field while a borrow reads through it. |
| E1323 | A borrow of a value made in place, or of a global that can change, outlives its statement. |
| E1328 | `&x` is lent to a `&mut` parameter, or a `&mut T \| None` is assigned a `&mut T` by its bare name. |
| E1330 | `&mut` of a copied value where nothing can hold its place: a computed result, an object's narrow field kept in a field, a parameter's default. |
| E1331 | A shared borrow is lent on mutably. |
| E1345 | A method keeps a borrow that the base's method it overrides does not. |
| E1346 | A function that may keep what a parameter borrows is used as a value. |
| E1347 | A place that cannot take a whole value is lent to a function that may store one, or to a name that stores one. |
| E1348 | A borrow that may be absent is written with parentheses around the borrow. |
| E1349 | A method that does not say it only reads is called through a shared borrow. |
| E1353 | An object that lends its place to a function it keeps is given, once made, one that may store a whole value. |
| E1354 | A C++ pointer that may lead back to an object is used while a borrow of the object is live. |

## Differences from Python and the reference design

- Python has no borrows: passing an object passes a counted reference, which
  is what passing an unmarked binding does here.
- A prefix `&` is always a borrow, however it is spaced (`& x`, `&(x)`).
