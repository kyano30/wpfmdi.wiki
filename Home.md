not English, sorry.  
***
現在は単なるメモで悪いですが日本語です。  
本来は Projects か Issues の内容ですが Wiki が簡単なので・・・  
### 最大化動作で動作不良と思われる部分
* MdiChild を Maximized にした時に適切な高さにならない。  
WindowStateValueChanged で適切な高さへ設定後に MdiContainer_SizeChanged が Theme Trigger のため起こる。  
この時 Menu のサイズ分を考慮しないサイズにされるため高さが大きくなる。  
  > MdiContainer_SizeChanged 内で変更する高さを修正。  
* WindowStatus を Maximized にセットした子を追加するとうまく動作しない。  
WindowStateValueChanged  
OnApplyTemplate  
MdiChild_Loaded  
MdiChild_GotFocus  
という順序で動作するので色々予定外動作になる。  
  > Add 時に Normal に戻す事で下と同等動作に修正。よって下が直れば直るが無駄処理は多い・・・
* Loaded で WindowStatus を Maximized に変更してもうまく動作しない。  
OnApplyTemplate  
MdiChild_Loaded  
WindowStateValueChanged  
MdiChild_GotFocus  
の順序なので ActiveMdiChild が切替るのが予定より遅い。  
  > Children_CollectionChanged の Add 処理で適切に ActiveMdiChild を先にセットするよう修正。  
* ActiveMdiChild が Maximized の状態で MdiChild を追加してもうまく動作しない。  
Loaded で WindowStatus を Maximized にするので上記状況になる。  
  > 上記動作が直ればこれも直る。  
