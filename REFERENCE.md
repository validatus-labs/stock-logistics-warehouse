# stock_picking_stage: test reference for OCA PR #2634

These files provide five additional regression tests for
[OCA/stock-logistics-warehouse#2634](https://github.com/OCA/stock-logistics-warehouse/pull/2634).

The test commit starts directly from that PR's public head,
`0b91c7c05eeb40c9e276ce98c1dcbda1a17d4aa1`. Its complete diff contains the two test files below.

## Review the files

- [Five regression tests](stock_picking_stage/tests/test_stock_picking_stage.py)
- [Test-module import](stock_picking_stage/tests/__init__.py)
- [Standalone test commit](https://github.com/validatus-labs/stock-logistics-warehouse/commit/f2b2f746116946ea3047899d74b8607d17cc7e83)
- [Exact two-file comparison](https://github.com/validatus-labs/stock-logistics-warehouse/compare/0b91c7c05eeb40c9e276ce98c1dcbda1a17d4aa1...f2b2f746116946ea3047899d74b8607d17cc7e83)
- [Downloadable tests patch](reference/stock_picking_stage-tests.patch)

The standalone test commit is `f2b2f746116946ea3047899d74b8607d17cc7e83`.
The reference note and downloadable patch are stored in a separate documentation commit.

## What the tests cover

1. Creating, updating and deleting stages as an inventory manager, including the default colour range.
2. Assigning, changing and clearing a picking's stage as a normal inventory user.
3. Allowing users to read stage definitions while preventing them from creating, changing or deleting them.
4. Related code and colour values after stage updates, including an empty code.
5. The stage fields and ribbon declaration in the combined picking form.

The form test inspects the resolved XML view. Browser rendering and JavaScript behaviour require separate checks.

## Reuse the test commit

From your checkout of the migration branch:

```sh
git fetch https://github.com/validatus-labs/stock-logistics-warehouse.git reference/19.0-stock-picking-stage-tests
git cherry-pick f2b2f746116946ea3047899d74b8607d17cc7e83
```

Alternatively, download the tests patch and apply it from the repository root:

```sh
git apply --check stock_picking_stage-tests.patch
git apply stock_picking_stage-tests.patch
```

Run the module tests in the receiving Odoo 19 environment before merging.

## Verification of this reference

- Both Python files pass syntax parsing.
- The patch adds exactly the two test files and reproduces their exact bytes when applied.
- The test source contains the five test methods listed above.
- A fresh Odoo execution against the receiving migration branch is still required; preparing this reference did not run Odoo.

This branch is review material for the existing contribution. It does not record a release or QA approval.

## Existing catalogue and translations

These files are already available in OCA's `18.0` branch and can be reviewed separately:

- [Translation catalogue](https://github.com/OCA/stock-logistics-warehouse/blob/2517e1866ff045d4f7756dcd7bb40275cc17c712/stock_picking_stage/i18n/stock_picking_stage.pot)
- [Italian translation](https://github.com/OCA/stock-logistics-warehouse/blob/2517e1866ff045d4f7756dcd7bb40275cc17c712/stock_picking_stage/i18n/it.po)
- [Slovenian translation](https://github.com/OCA/stock-logistics-warehouse/blob/2517e1866ff045d4f7756dcd7bb40275cc17c712/stock_picking_stage/i18n/sl.po)

The links are pinned to `2517e1866ff045d4f7756dcd7bb40275cc17c712`.
Their headers identify Odoo 18.0, so they are translation sources to review and update for the Odoo 19 migration.
The existing last-translator credits include **mymage** and **Matjaz Mozetic**.
Retain the original headers and contributor credits when carrying this work forward.

## Attribution and licence

The tests were contributed by [FaizanHaider108](https://github.com/FaizanHaider108) and are published here unchanged by Validatus.
The test file retains its original **AGPL-3.0-or-later** notice.
Upstream module authorship and contributor credits remain with their original authors.
