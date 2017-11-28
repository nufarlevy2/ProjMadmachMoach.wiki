DlgH = figure('position',[5,5,0,0,]);
H = uicontrol('Style', 'PushButton','String', 'Break', 'Callback', 'delete(gcbf)');
while (ishandle(H))
   %do something;
   disp(0);
end


