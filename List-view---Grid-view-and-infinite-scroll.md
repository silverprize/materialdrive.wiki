**List view**  
```
<md-list flex layout="column">
  <md-virtual-repeat-container>
    <md-list-item md-virtual-repeat></md-list-item>
  </md-virtual-repeat-container>
</md-list>
```
Infinite scroll is based on `md-on-demand` mechanism of `md-virtual-repeat`.

**Grid view**  
```
<div infinite-scroll>
  <div flex>
    <md-grid-list>
      <md-grid-tile ng-repeat></md-grid-tile>
    </md-grid-list>
  </div>
</div>
```
`md-virtual-repeat` isn't compatible with `md-grid-list` thus use `infinite-scroll` as an alternative for infinite scroll.
