Welcome to the wpfmdi wiki!  
  
現在は単なるメモ。悪いですが日本語です。  
本来は Projects か Issues に書き留める内容。  
  
# 最大化動作で動作不良と思われる部分  
　・MdiChild を Maximized にした時、MdiContainer_SizeChanged が Theme の Trigger で起こる。  
　　この時 Menu のサイズ分を考慮しないサイズにされるため高さが大きくなる。  
　　※MdiContainer_SizeChanged 内で変更する高さを修正。  
　・WindowStatus を Maximized にセットした子を追加するとうまく動作しない。  
　　WindowStateValueChanged  
　　OnApplyTemplate  
　　MdiChild_Loaded  
　　MdiChild_GotFocus  
　　という順序で動作するので色々と予定外動作になる。  
　　※Children_CollectionChanged 内 Add 時に ActiveMdiChild が Maximized 時と同等動作に修正。よって下が直れば直る。  
　・Loaded で WindowStatus を Maximized に変更してもうまく動作しない。  
　　OnApplyTemplate  
　　MdiChild_Loaded  
　　WindowStateValueChanged  
　　MdiChild_GotFocus  
　　の順序なので ActiveMdiChild が切替るのが予定より遅い。  
　　※Children_CollectionChanged 内 Add 時に ActiveMdiChild が Maximized 時は先に ActiveMdiChild に設定するよう修正。  
　・ActiveMdiChild が Maximized の状態で MdiChild を追加してもうまく動作しない。  
　　Loaded で WindowStatus を Maximized にするので上記状況になる。  
　　※上記動作が直ればこれも直る。  
